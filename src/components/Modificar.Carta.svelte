<script lang="ts">
    import { putData } from "$root/services/httpClient.services";
    import { PUBLIC_API_KEY } from '$env/static/public';
    import { S3ImageUploader } from "$root/services/s3.connect.services";
    import { createEventDispatcher, onMount } from "svelte";
    import Button from "./Button.svelte";
    import { showToastSwal } from "$root/services/mi.swal";
    import type { Carta } from "$root/types";

    export let itemCarta: Carta = {} as Carta
    let _loaderStatus = 0
    let urlImage = ''
    let imgCartaVisible = false;
    let s3ImageUploader = new S3ImageUploader();
    let isCategoriaHabilitada = false;
    let fileInput: FileList | undefined;
    let cartaEsPdf = false;

    const MB = 1024 * 1024;
    // Tope de documento de WhatsApp: más grande no le llega al cliente.
    const MAX_PDF_BYTES = 100 * MB;
    // Ghostscript en el backend puede tardar con PDFs grandes: más que el
    // timeout de 30s del httpClient.
    const OPTIMIZAR_TIMEOUT_MS = 150000;
    const esPdf = (nombre: string | null | undefined) => /\.pdf$/i.test(nombre || '');
    const aMB = (bytes: number) => `${(bytes / MB).toFixed(1)} MB`;

    const dispatch = createEventDispatcher()

    // cuando se carga el componente
    onMount(() => {        
        if ( itemCarta.url_carta !== 'null' && itemCarta.url_carta !== null && itemCarta.url_carta !== '' && itemCarta.url_carta !== undefined) {
            imgCartaVisible = true
            cartaEsPdf = esPdf(itemCarta.url_carta)
            urlImage = s3ImageUploader.getImageUrl(itemCarta.url_carta)        
        }      
        
        isCategoriaHabilitada = itemCarta.visible_cliente === '1'
    });

    // Sube la carta (imagen o PDF) a S3. Devuelve true si subió un PDF.
    // Si la subida falla LANZA: guardar igual dejaría url_carta apuntando a un
    // archivo que no existe y el bot mandaría un link muerto.
    async function subirCarta(): Promise<boolean> {
        const fileData = fileInput?.[0] || null;
        if (!fileData) return false;

        const pdf = fileData.type === 'application/pdf' || esPdf(fileData.name);
        if (pdf && fileData.size > MAX_PDF_BYTES) {
            throw new Error(`El PDF pesa ${aMB(fileData.size)}; WhatsApp acepta hasta ${aMB(MAX_PDF_BYTES)}`);
        }
        const _nomCarta = itemCarta.descripcion.toLowerCase().trim().replace(/ /g, '_');
        const fileName = `${itemCarta.idsede}${itemCarta.idorg}_${_nomCarta}.${pdf ? 'pdf' : 'jpg'}`;

        if (pdf) await s3ImageUploader.uploadPdf(fileName, fileData);
        else await s3ImageUploader.uploadImage(fileName, fileData);
        itemCarta.url_carta = fileName;
        return pdf;
    }

    // Comprime el PDF en el backend (Ghostscript) si supera el umbral. Falla-abierto:
    // si no se pudo, el PDF original ya quedó subido y el bot lo manda igual.
    async function optimizarPdf(): Promise<string> {
        try {
            const rpt = await fetch(`${PUBLIC_API_KEY}/chat-bot/carta-pdf-optimizar/${itemCarta.idsede}/${itemCarta.idcategoria}`, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    Authorization: `Bearer ${localStorage.getItem('token') || ''}`
                },
                body: '{}',
                signal: AbortSignal.timeout(OPTIMIZAR_TIMEOUT_MS)
            });
            const r = await rpt.json();
            return r?.optimizado ? `PDF optimizado: ${aMB(r.antes)} → ${aMB(r.despues)}` : '';
        } catch {
            return '';
        }
    }

    // Reindexa el tachado de agotados con la imagen nueva. Es best-effort y
    // TOTALMENTE silencioso: se usa fetch directo y no los helpers del httpClient
    // porque esos muestran un toast rojo antes de lanzar, y el operador no debe ver
    // errores de una función que quizá ni tiene activada (carta_tachado en 'off'),
    // por ejemplo si el panel se despliega antes que el backend. Idempotente en el
    // backend por el ETag de S3, así que reintentar de más no cuesta nada.
    function reindexarCartaSilencioso() {
        try {
            fetch(`${PUBLIC_API_KEY}/chat-bot/carta-indexar/${itemCarta.idsede}`, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    Authorization: `Bearer ${localStorage.getItem('token') || ''}`
                },
                body: '{}'
            }).catch(() => { /* silencio: el indexado es best-effort */ })
        } catch { /* silencio */ }
    }

    // guardamos los datos de la carta
    async function guardarCarta() {
        _loaderStatus = 1
        try {
            const subioPdf = await subirCarta()

            delete itemCarta.nom_dias
            delete itemCarta.img_visible
            
            await putData('chat-bot',`update-carta/${itemCarta.idcategoria}`, itemCarta)

            const avisoPdf = subioPdf ? await optimizarPdf() : ''

            reindexarCartaSilencioso()

            showToastSwal('success', avisoPdf ? `Se guardo correctamente. ${avisoPdf}` : 'Se guardo correctamente')
            dispatch('close')
        } catch (error: any) {
            showToastSwal('error', error?.message?.startsWith('El PDF') ? error.message : 'Error al guardar la carta', 4000)
        } finally {
            _loaderStatus = 0
        }
    }


    function habilitarCategoria() {
        isCategoriaHabilitada = !isCategoriaHabilitada;
        itemCarta.visible_cliente = isCategoriaHabilitada ? '1' : '0';
    }

</script>

<div style="max-width: 350px;">
    <div class="flex justify-between">
        <div>
            <h3>{itemCarta.descripcion}</h3>
        </div>
        <div class="flex items-center gap-2">
            <span class="text-xs {isCategoriaHabilitada ? 'text-green-600' : 'text-red-500'}">
                {isCategoriaHabilitada ? 'Habilitada' : 'Deshabilitada'}
            </span>
            <label class="toggle-switch">
                <input type="checkbox" bind:checked={isCategoriaHabilitada} on:change={() => itemCarta.visible_cliente = isCategoriaHabilitada ? '1' : '0'}>
                <span class="toggle-slider"></span>
            </label>            
        </div>
    </div>
    <p hidden={isCategoriaHabilitada} class="fs-10 text-red-500">Esta carta NO esta disponible para el cliente</p>
    <hr>
    <br>
    <div>
        <!-- subir imagen de la carta -->
        <div class="mt-5">
            <div class="flex justify-between">
                <div>
                    <h4>Imagen o PDF de la carta</h4>
                    <p class="fs-10 text-gray-500">Archivo que se compartirá con los clientes. Si el PDF pesa mucho se comprime solo.</p>
                </div>
                <div>
                    {#if imgCartaVisible && cartaEsPdf}
                        <a href={urlImage} target="_blank" rel="noopener" class="text-2xl" aria-label="Ver carta en PDF">📄</a>
                    {:else}
                        <img hidden={!imgCartaVisible} src={urlImage} alt="img-carta" width="30px">
                    {/if}
                </div>
            </div>

            <input type="file" accept="image/png, image/jpeg, application/pdf" bind:files={fileInput}>
        </div>
        
        <Button icon="fa fa-save" color="primary" loader={_loaderStatus} on:click={guardarCarta}>Guardar Cambios</Button>    
    </div>

</div>

<style>
    .toggle-switch {
        position: relative;
        display: inline-block;
        width: 40px;
        height: 22px;
        flex-shrink: 0;
    }

    .toggle-switch input {
        opacity: 0;
        width: 0;
        height: 0;
    }

    .toggle-slider {
        position: absolute;
        cursor: pointer;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background-color: #ef4444;
        transition: 0.3s;
        border-radius: 22px;
    }

    .toggle-slider:before {
        position: absolute;
        content: "";
        height: 16px;
        width: 16px;
        left: 3px;
        bottom: 3px;
        background-color: white;
        transition: 0.3s;
        border-radius: 50%;
    }

    .toggle-switch input:checked + .toggle-slider {
        background-color: #22c55e;
    }

    .toggle-switch input:checked + .toggle-slider:before {
        transform: translateX(18px);
    }
</style>
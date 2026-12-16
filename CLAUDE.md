# CLAUDE.md — Registro de Viajeros · Club Del Mar

## Qué es
Formulario web de registro legal de viajeros (RD 933/2021, SES.HOSPEDAJES) para **un único alojamiento**:
Club Del Mar · NRA `VT-447908-A` · Avd. Benidorm, 18 (Comunitat Valenciana).
Publicado en GitHub Pages, una carpeta por alojamiento (dos apps separadas, sin ámbitos solapados):
- Club Del Mar: `clubdelmar/` → https://clubdelmar.github.io/Registro/clubdelmar/
- Góngora 4: `gongora4/` → https://clubdelmar.github.io/Registro/gongora4/
- `index.html` de la raíz solo redirige a `clubdelmar/` conservando `?…`, para que los enlaces antiguos de huéspedes sigan valiendo. No tiene manifest: no es instalable. No poner lógica ahí.

## Sobre el propietario
- **No programa.** Explicar en español llano, sin jerga; Claude hace los cambios.
- Respuestas: empezar con un resumen, viñetas, directas. Si algo no se sabe con certeza (sobre todo normativa), decirlo.

## Flujo de uso
1. **Propietario** abre `?modo=propietario`, pone fechas y método de pago → genera un enlace y lo envía al huésped por WhatsApp.
2. **Huésped** abre el enlace (fechas y pago vienen en la URL: `?entrada=&salida=&pago=`), rellena y pulsa enviar → se abre WhatsApp hacia `WA_NUM` con un resumen + el JSON.
3. **Propietario** pega el JSON (o carga el fichero) en el visor de `?modo=propietario`, lo revisa y, en la sección **E · Exportar a SES**, completa lo que falte y descarga el XML.
4. Sube ese XML en el portal SES.HOSPEDAJES → «Alta masiva de comunicaciones» (tipo: partes de viajeros).

Usuarios: huésped y propietario, en **móvil y ordenador por igual**. Idiomas: **español + inglés** (todas las etiquetas bilingües; no añadir más idiomas).

## Arquitectura (no cambiar)
- **Toda la lógica en `<carpeta>/index.html`** (HTML + CSS + JS en línea). Sin backend, sin base de datos, sin build, sin librerías ni CDN externos.
- App instalable (PWA): `<carpeta>/manifest.webmanifest` + `<carpeta>/icons/`, con `scope` `./` (su propia carpeta). Instalables en móvil y en Windows (Chrome/Edge: icono de instalar en la barra de direcciones), comprobado con Chromium; no hace falta nada específico de Windows. Se abre en `?modo=propietario`. Sin service worker a propósito: así cada cambio publicado llega sin cachés viejas. Si se cambia el icono, regenerar los tres PNG (192, 512 y 180 para iPhone).
- Constantes al inicio del `<script>`: `WA_NUM`, `BASE_URL`.
- El JSON que viaja por WhatsApp tiene la forma `{alojamiento, viajero_1, viajero_2, menor, declaracion, meta}` (`meta.version`, actual `1.2`, que añade `viajero_2.parentesco`; la `1.0` usaba `provincia_pais` en vez de `pais`/`cp`/`sexo`). Si cambia un campo, cambiar a la vez `enviarWhatsApp()` (genera) y `mostrarVisor()` (lee), y subir `meta.version`; el visor debe seguir leyendo JSON antiguos.

## Privacidad (regla dura)
- Los datos de huéspedes (documento, fechas de nacimiento, teléfono, email) **solo** viajan por WhatsApp/JSON.
- **Nunca**: guardarlos en servidores, localStorage persistente, analítica, fuentes/scripts de terceros, ni subir datos reales al repo. Para pruebas usar datos inventados.

## No tocar sin preguntar
- El número de WhatsApp `WA_NUM`.

## Git
- Trabajar en rama, commit y push a esa rama. **No** fusionar ni hacer push a `main` (main = web publicada) salvo que el propietario lo pida. No abrir PR salvo petición.

## Antes de dar un cambio por terminado
Probar con Playwright (Chromium ya instalado) sobre el `index.html` local de la carpeta tocada (para manifest/redirección: servir `/home/user` con `python3 -m http.server` y abrir `/Registro/…`):
1. La página carga sin errores en consola, en modo huésped y en `?modo=propietario`.
2. Vista móvil (≈390 px de ancho) y escritorio se ven bien.
3. Ida y vuelta: rellenar como huésped con datos falsos → capturar el JSON del mensaje → pegarlo en el visor → no se pierde ningún dato. También el enlace generado rellena fechas y pago.
4. Revisar el texto del mensaje de WhatsApp que se genera (interceptar `window.open`, no abrir WhatsApp).

## Pendientes
- Poner el código de establecimiento SES de Góngora 4 en `gongora4/index.html` (`SES_COD`) cuando el propietario lo tenga.

## Exportación SES.HOSPEDAJES
- Formato: XML de «Alta masiva de comunicaciones» v1.1.0 (Ministerio del Interior, 2024), parte de viajeros, namespace `http://www.neg.hospedajes.mir.es/altaParteHospedaje`. El orden de las etiquetas sigue la plantilla oficial: no cambiarlo.
- Constantes: `SES_COD` (código de establecimiento SES: Club Del Mar `0000491374`, Góngora 4 aún vacío → se escribe al exportar; sigue editable en la sección E), `HORA_ENTRADA` 17:00, `HORA_SALIDA` 12:00. `NUM_HABITACIONES` (Club Del Mar 1, Góngora 4 2) e `INTERNET` `true` (los dos tienen wifi). No se mandan los datos opcionales del pago (fecha, medio, titular, caducidad).
- Decisiones tomadas: referencia = APELLIDO-AAAAMMDD de entrada; fecha de contrato = fecha de la declaración; todas las personas con rol `VI`; edades a la fecha de entrada: parentesco si hay menores de 18 (manual SES v1.1.0); documento desde 14 años (decisión del propietario; el manual SES solo lo exige a mayores de edad, el RD 933/2021 art. 4.2 pone el corte de firma en 14); el menor usa la dirección y contacto del titular; el parentesco se envía en el titular (p. ej. `PM`) y el inverso en el menor (`HJ`), porque el manual y el ejemplo oficial se contradicen; «Permiso de residencia» → `OTRO`.
- Países y nacionalidades: tabla `PAISES` (ISO 3166-1 alfa-3, validada con la lista ISO). El código INE del municipio (residentes en España) se escribe a mano al exportar.
- No verificado: que el portal acepte el fichero; la primera vez, subir uno de prueba y revisar los errores que marque.

## Segundo alojamiento: Góngora 4 (`gongora4/`)
- Copia independiente en `gongora4/index.html` (+ su `manifest.webmanifest`, con sus propios iconos en `gongora4/icons/`). URL: https://clubdelmar.github.io/Registro/gongora4/ . Club Del Mar (`clubdelmar/`) no se toca.
- Hasta 5 personas (`MAX_VIAJEROS`), adultos o niños; el titular debe ser mayor de edad. Datos fijos en la constante `ALOJ` (NRA `VT-469729-A`, Calle Góngora, 4). Icono propio verde «Gon» en `gongora4/icons/`.
- JSON propio `{alojamiento, viajeros:[…], declaracion, meta}` con `meta.version` `2.0`; sin campos vacíos para acortar el mensaje. El visor rechaza JSON de Club Del Mar.
- Menores de 18: parentesco obligatorio. Documento desde 14 años. Menores de 14: solo nombre, apellido, fecha de nacimiento y parentesco. Viajero sin dirección o contacto propio → usa los del titular. El titular lleva el parentesco del primer menor.
- Mensaje de 5 viajeros ≈ 1.350 caracteres (URL ≈ 2.200). Plan B en la página: botón «Copiar mensaje» por si WhatsApp abre el chat vacío o lo corta.
- Un arreglo en la parte común (SES, países…) hay que hacerlo en los dos `index.html`.

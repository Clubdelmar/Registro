# CLAUDE.md — Registro de Viajeros · Club Del Mar

## Qué es
Formulario web de registro legal de viajeros (RD 933/2021, SES.HOSPEDAJES) para **un único alojamiento**:
Club Del Mar · NRA `VT-447908-A` · Avd. Benidorm, 18 (Comunitat Valenciana).
Publicado en GitHub Pages: https://clubdelmar.github.io/Registro

## Sobre el propietario
- **No programa.** Explicar en español llano, sin jerga; Claude hace los cambios.
- Respuestas: empezar con un resumen, viñetas, directas. Si algo no se sabe con certeza (sobre todo normativa), decirlo.

## Flujo de uso
1. **Propietario** abre `?modo=propietario`, pone fechas y método de pago → genera un enlace y lo envía al huésped por WhatsApp.
2. **Huésped** abre el enlace (fechas y pago vienen en la URL: `?entrada=&salida=&pago=`), rellena y pulsa enviar → se abre WhatsApp hacia `WA_NUM` con un resumen + el JSON.
3. **Propietario** pega el JSON (o carga el fichero) en el visor de `?modo=propietario`, lo revisa, lo descarga y lo pasa **a mano** a SES.HOSPEDAJES.

Usuarios: huésped y propietario, en **móvil y ordenador por igual**. Idiomas: **español + inglés** (todas las etiquetas bilingües; no añadir más idiomas).

## Arquitectura (no cambiar)
- **Un único archivo `index.html`** (HTML + CSS + JS en línea). Sin backend, sin base de datos, sin build, sin librerías ni CDN externos.
- Constantes al inicio del `<script>`: `WA_NUM`, `BASE_URL`.
- El JSON que viaja por WhatsApp tiene la forma `{alojamiento, viajero_1, viajero_2, menor, declaracion, meta}` (`meta.version`). Si cambia un campo, cambiar a la vez `enviarWhatsApp()` (genera) y `mostrarVisor()` (lee), y subir `meta.version`; el visor debe seguir leyendo JSON antiguos.

## Privacidad (regla dura)
- Los datos de huéspedes (documento, fechas de nacimiento, teléfono, email) **solo** viajan por WhatsApp/JSON.
- **Nunca**: guardarlos en servidores, localStorage persistente, analítica, fuentes/scripts de terceros, ni subir datos reales al repo. Para pruebas usar datos inventados.

## No tocar sin preguntar
- El número de WhatsApp `WA_NUM`.

## Git
- Trabajar en rama, commit y push a esa rama. **No** fusionar ni hacer push a `main` (main = web publicada) salvo que el propietario lo pida. No abrir PR salvo petición.

## Antes de dar un cambio por terminado
Probar con Playwright (Chromium ya instalado) sobre `index.html` local:
1. La página carga sin errores en consola, en modo huésped y en `?modo=propietario`.
2. Vista móvil (≈390 px de ancho) y escritorio se ven bien.
3. Ida y vuelta: rellenar como huésped con datos falsos → capturar el JSON del mensaje → pegarlo en el visor → no se pierde ningún dato. También el enlace generado rellena fechas y pago.
4. Revisar el texto del mensaje de WhatsApp que se genera (interceptar `window.open`, no abrir WhatsApp).

## Errores conocidos
- `descargarJSON()`: `.replace(/s+/g,"_")` debería ser `/\s+/g` (ahora sustituye la letra «s», no los espacios, en el nombre del fichero).

## Pendientes
- **Exportar para SES.HOSPEDAJES**: generar un fichero en el formato de carga del Ministerio del Interior a partir del JSON. Antes de implementarlo, verificar el formato oficial vigente (no suponerlo).

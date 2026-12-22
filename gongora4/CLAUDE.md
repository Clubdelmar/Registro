# Góngora 4: detalles propios

Las reglas generales están en el `CLAUDE.md` de la raíz.

- Hasta 5 personas (`MAX_VIAJEROS`), adultos o niños; el titular debe ser mayor de edad. Datos fijos en la constante `ALOJ` (NRA `VT-469729-A`, Calle Góngora, 4). Icono propio verde «Gon» en `gongora4/icons/`.
- JSON propio `{alojamiento, viajeros:[…], declaracion, meta}` con `meta.version` `2.0`; sin campos vacíos para acortar el mensaje. El visor rechaza JSON de Club Del Mar.
- Menores de 18: parentesco obligatorio. Documento desde 14 años. Menores de 14: solo nombre, apellido, fecha de nacimiento y parentesco. Viajero sin dirección o contacto propio → usa los del titular. El titular lleva el parentesco del primer menor.
- Mensaje de 5 viajeros ≈ 1.350 caracteres (URL ≈ 2.200). Plan B en la página: botón «Copiar mensaje» por si WhatsApp abre el chat vacío o lo corta.

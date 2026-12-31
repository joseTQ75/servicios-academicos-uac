# Servicios Académicos UAC — Ciclo Vacacional 2027-0 (versión para tótem)

Réplica exacta, en un solo archivo (`index.html`), de la página publicada en
Google Sites:

- https://sites.google.com/view/serviciosacademicosuac/inicio

Es una página **estática y pública: no pide cuenta institucional, no tiene
inicio de sesión y no guarda contraseñas**. Por eso es segura para mostrar en
un tótem público: nadie puede entrar a una cuenta desde esta página.

Secciones que incluye (igual que la original):

- Resumen y cuenta regresiva del Ciclo Vacacional 2027-0
- Reglamento de matrícula (Res. 711-CU-2026, Res. 777-CU-2026 y calendario Res. 571-2026-VRAC)
- Calendario del Ciclo Vacacional 2027-0 (40 actividades)
- Preguntas frecuentes
- Asistente virtual de consultas
- Enlaces a los documentos oficiales en PDF (carpeta de Google Drive) y WhatsApps de la DSA

El logo y la foto del campus están guardados en la carpeta `assets/`, para que
la página no dependa de enlaces externos de imágenes.

## 1) Publicarla en GitHub Pages (gratis, sin cuenta institucional)

1. En <https://github.com> crea una cuenta si no tienes una.
2. Crea un repositorio **público** (ej.: `servicios-academicos-uac`).
3. Sube estos archivos a la raíz del repositorio:
   - `index.html`
   - `.nojekyll` (archivo vacío)
   - carpeta `assets/` (con `logo-uandina-icono.svg` y `campus-uac.jpg`)
   - este `README.md` es opcional.
4. Entra a **Settings → Pages**.
5. En *Build and deployment → Source* elige **Deploy from a branch**,
   rama `main` y carpeta `/ (root)`. Guarda.
6. Espera 1-2 minutos. Tu dirección será:

   ```
   https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/
   ```

> ⚠️ **Importante — documentos oficiales:** los botones de PDF apuntan a una
> carpeta de Google Drive. Para que cualquier estudiante pueda abrirlos desde
> esta página pública (y desde el tótem), esa carpeta debe estar compartida
> como **“Cualquier persona con el enlace → Lector”**. Si está restringida a
> cuentas institucionales, los PDF no abrirán sin sesión.

## 2) Ponerla en el tótem 21.5" (Android, modelo RCS-220SDUTAZ-PCAP)

1. Conecta el equipo a WiFi o por cable RJ45.
2. Abre el navegador del equipo y entra a la dirección de GitHub Pages
   (la del paso 1.6).
3. Pon el navegador en **pantalla completa / modo quiosco** si el equipo lo
   permite, y si Android ofrece **fijar pantalla (screen pinning)**, actívalo:
   así el estudiante no puede salir de la página ni abrir ajustes.
4. **No inicies sesión con ninguna cuenta institucional** en el tótem y no
   guardes contraseñas en él. Esta página no lo necesita.
5. Deja el tótem encendido: la pantalla se mantiene activa mientras la página
   está visible.

La página ya incluye dos protecciones pensadas para pantalla pública:

- No aparece el menú al mantener presionado (clic derecho / toque largo).
- Si no se toca nada durante **3 minutos**, cierra cualquier ventana abierta
  y vuelve sola al inicio.

## 3) Actualizar la información

Esta página es un solo archivo. Para cambiar fechas o textos:

1. Edita `index.html` (busca el texto con Ctrl+F).
2. Sube el cambio al repositorio en GitHub (reemplaza el archivo).
3. GitHub Pages se actualiza en 1-2 minutos.
4. En el tótem recarga la página (botón de recargar del navegador) para ver
   la versión nueva.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la página (diseño, textos, calendario, asistente virtual). |
| `assets/logo-uandina-icono.svg` | Emblema UAC del encabezado y pie. |
| `assets/campus-uac.jpg` | Foto del campus de fondo del inicio. |
| `.nojekyll` | Para que GitHub Pages publique los archivos tal cual. |

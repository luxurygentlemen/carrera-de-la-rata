# La carrera de la rata

App web instalable (PWA) para registrar activos, pasivos, ingresos y gastos al estilo de Robert Kiyosaki, y medir cuánto falta para que el ingreso pasivo cubra tus gastos.

## Archivos
- `index.html`: toda la app (diseño + lógica).
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`: lo que la hace instalable.
- `sw.js`: hace que funcione sin internet.

## Ponerla online gratis (GitHub Pages)
1. Creá un repositorio en GitHub y subí estos archivos.
2. En el repo: Settings → Pages → Source: "Deploy from a branch" → rama `main`, carpeta `/ (root)`.
3. En un par de minutos queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Instalarla
- **Android / compu (Chrome, Edge):** abrí el link → Ajustes → "Instalar en este dispositivo" (o el ícono de instalar en la barra de direcciones).
- **iPhone:** abrí el link en Safari → Compartir → "Agregar a inicio".

## Tus datos
Se guardan solo en el dispositivo (localStorage), no en ningún servidor. Para pasarlos entre celular y compu usá Ajustes → Copia de seguridad / Restaurar. Hacé una copia de vez en cuando.

## Probarla en tu compu
```
python3 -m http.server 8000
```
y abrí http://localhost:8000

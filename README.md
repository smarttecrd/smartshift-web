# smartshift-web

Sitio comercial de **SmartShift** (control de asistencia y horas extras). HTML/CSS estático, sin build, publicado en GitHub Pages. Misma línea de trabajo que `smartpos-web`.

## Archivos

- `index.html` — portada (ponches → descuentos → horas extras → funciones → capturas → relojes → cómo empezar → promoción → preguntas → contacto).
- `style.css` — estilos. Marca: naranja `#ffac00` + oscuro `#171c22`, tipografía Poppins (títulos) y Segoe UI/sistema (texto).
- `assets/app/*.webp` — capturas reales del BackOffice (empresa de demostración `demo.smartshiftapp.net`, sin datos de clientes).
- `assets/hikvision-*.jpg` — fotos de referencia de Hikvision (ver créditos en los `alt`).
- `privacidad.html`, `terminos.html` — páginas legales. Los términos son un borrador general: **requieren revisión legal**.
- `tools/version-assets.py` — añade `?v=<hash>` a los assets para romper la caché de GitHub Pages.

## Promoción

El bloque `<section id="promo">` de `index.html` está oculto (`hidden`). Para publicar una oferta: quitar `hidden`, cambiar título, texto y vigencia, y publicar. No inventar precios ni condiciones.

## Formulario de demo

Hoy abre WhatsApp (809-595-9437) con la solicitud preparada; alternativa por correo a `ventas@smartshiftapp.net`. No guarda datos. Cuando exista la captura de leads en el CRM, poner `FORM_URL` y la clave reCAPTCHA en el script del final de `index.html` (ver `smartpos-web`).

## Publicar

```powershell
python tools/version-assets.py
git add -A; git commit -m "..."; git push
```

Vista previa local: `python -m http.server 8791` y abrir `http://localhost:8791/?noanim` (`?noanim` desactiva Analytics).

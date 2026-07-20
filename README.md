# Sitio + Landings · Claudia Pérez González (Psicología)

Sitio estático, sin build ni dependencias. Listo para Vercel.

## Estructura

```
index.html               → Sitio institucional (la "web madre")
terapia-individual.html  → Landing Google Ads: ansiedad, depresión, estrés...
terapia-de-pareja.html   → Landing Google Ads: pareja
hipnosis-clinica.html    → Landing Google Ads: hipnosis clínica
privacidad.html          → Política de privacidad (requisito de Google Ads)
assets/styles.css        → Estilos compartidos
assets/main.js           → Formulario→WhatsApp, tracking, animaciones
vercel.json              → cleanUrls (las URLs quedan sin .html)
```

Con `cleanUrls`, las páginas quedan como:
`tudominio.vercel.app/terapia-individual`, `/terapia-de-pareja`, `/hipnosis-clinica`.
Cada una es la URL final de su campaña de Ads (una campaña/grupo → una landing).

## Publicar en Vercel

**Opción A — arrastrar y soltar:** entra a https://vercel.com, inicia sesión y
arrastra esta carpeta completa. Te da una URL `.vercel.app`.

**Opción B — CLI:**
```bash
npm i -g vercel
cd site-claudia
vercel          # preview
vercel --prod   # producción
```

## ⚙️ Configurar conversiones (IMPORTANTE para Google Ads)

Sin esto, Ads corre a ciegas. Dos pasos:

**1. Pega el snippet de Google en el `<head>` de las 3 landings.**
Busca el bloque comentado `GOOGLE TRACKING` en cada archivo y pega ahí el
código oficial que te da Google Ads / GA4. Ejemplo (reemplaza los IDs):

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXXX');   // tu ID de Google Ads
  gtag('config', 'G-XXXXXXXXXX');    // tu ID de GA4 (opcional)
</script>
```

**2. Rellena los IDs en `assets/main.js`** (arriba del todo, `LP_CONFIG`):
```js
googleAdsId: 'AW-XXXXXXXXXX',
conversionLabel: 'AbC-D_efG',   // etiqueta de la conversión "Lead" en Ads
ga4Id: 'G-XXXXXXXXXX'
```

Con eso, cada vez que alguien envía el formulario o toca "Escribir por
WhatsApp"/"Llamar", se dispara una conversión en Google Ads y un evento
`generate_lead` en GA4. Los botones ya están cableados (atributo `data-lead`).

### Cómo funciona el formulario
No hay servidor: al enviarlo, abre WhatsApp con un mensaje prellenado
(nombre + motivo + modalidad) hacia +56 9 9156 9413. Simple y fiable en hosting
estático. El número está en `assets/main.js` (`whatsappNumber`).

## Antes de pautar — checklist honesto
- [ ] Reemplazar `EJEMPLO.vercel.app` en las etiquetas `<link rel="canonical">` por el dominio real.
- [ ] Pegar el snippet de Google y los IDs (arriba).
- [ ] Revisar la política de privacidad con la profesional (y ojalá un abogado).
- [ ] Confirmar que las afirmaciones sean verificables. Google Ads puede rechazar afirmaciones no comprobables en salud.
- [ ] Salud mental es categoría sensible en Google Ads: revisa las políticas de segmentación antes de gastar.
- [ ] Un único correo de contacto oficial (el sitio original tenía dos).

## Editar contenido
Textos, precios y teléfono están dentro de cada `.html` y en `assets/main.js`.
El diseño es común en `assets/styles.css`: cámbialo una vez y aplica a todo.

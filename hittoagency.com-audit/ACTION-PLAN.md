# Plan de acción — hittoagency.com

## Quick wins (días 1–7)

| # | Tarea | Prioridad | Dónde | Esfuerzo | Desbloquea | Cómo verificarlo | Indicador temprano |
|---|---|---|---|---|---|---|---|
| 1 | Títulos y descripciones únicos (CSV) | Alta | Codebase/CMS (Framer → Page Settings → SEO) | Bajo | CTR, rankings locales | Ver código fuente: 16 títulos distintos | Impresiones en GSC por "altea" / "costa blanca" |
| 2 | Un H1 por página, también en el móvil de la home | Alta | Codebase/CMS | Bajo | — | 1 H1 visible a 1366px y en móvil | — |
| 3 | Recuperar la sección "Quién está detrás" | Alta | Codebase/CMS | Bajo | E-E-A-T, schema Person | Al hacer scroll se ve "PepsiCo" en /about-us | Más tiempo en la página About |
| 4 | Corregir erratas y "dollar" → "euro" | Baja | Codebase/CMS | Bajo | — | Releer About y Paid Media | — |
| 5 | Cambiar el locale `en-AU` por `en` | Media | Codebase/CMS (Localization) | Bajo | — | `hreflang="en"` en el código fuente | — |
| 6 | Texto alternativo en las imágenes (logo incluido) | Media | Codebase/CMS | Bajo | Google Imágenes | <10 % sin alt en la home | — |
| 7 | Conectar Google Search Console y GA4 | Alta | Off-Site Accounts | Bajo | Medición de todo lo demás | Propiedad verificada | Primeras impresiones |

## Inversiones estratégicas (semanas 2–8)

| # | Tarea | Prioridad | Dónde | Esfuerzo | Depende de | Cómo verificarlo | Indicador temprano |
|---|---|---|---|---|---|---|---|
| 8 | JSON-LD ampliado + Service | Media | Codebase/CMS | Bajo | Confirmar el apellido y las URL de los perfiles | Rich Results Test sin errores | — |
| 9 | Google Business Profile (área de servicio) | Alta | Off-Site Accounts | Medio | — | Ficha verificada | Apariciones en Maps |
| 10 | Página de empresa en LinkedIn + altas en directorios (Clutch, Sortlist, DesignRush, SE Ranking) | Alta | Off-Site Accounts | Medio | 9 | HITTO aparece al buscar "HITTO Agency Altea" | Visitas de referencia |
| 11 | 2–3 casos de éxito en /projects | Alta | Codebase/CMS | Medio | Datos de clientes | /projects con resultados | Clics hacia Contacto |
| 12 | Página local "Agencia de marketing en Altea / Benidorm" | Alta | Codebase/CMS | Medio | 1 | URL indexada | Impresiones locales |
| 13 | 4–6 guías + preguntas frecuentes en los servicios | Media | Codebase/CMS | Alto | 12 | URLs indexadas | Impresiones de consultas informativas |

## Revisión a los 30 días (10 de enero de 2027)
- **Títulos únicos:** 16/16. **H1 visible:** 16/16 (desktop y móvil). **Bio visible:** sí.
- **Rich Results Test** de la home y de un servicio: 0 errores.
- **Repetir estas búsquedas:** "agencia marketing digital Altea", "digital marketing agency Costa Blanca", "\"HITTO Agency\" Altea", "agencia google ads costa blanca", "diseño web altea", "HITTO Agency". **Objetivo:** que HITTO (la web, la ficha o un directorio) aparezca en al menos 2 de las 6.
- **GSC:** que haya impresiones por términos que incluyan "altea" o "costa blanca".
- **Transporte:** comprobar que `curl -I http://hittoagency.com` redirige a `https://www.`.

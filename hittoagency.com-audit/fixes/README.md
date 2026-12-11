# Kit de correcciones — hittoagency.com

| Archivo | Dónde va | Listo para pegar |
|---|---|---|
| 01-organization-schema.jsonld | Framer → Site Settings → General → Custom Code → End of `<head>`, dentro de `<script type="application/ld+json">…</script>`. Sustituye el JSON-LD actual. | No (ver TO CONFIRM) |
| 02-service-schema.jsonld | Cada objeto, en el Custom Code de su página de servicio (Page Settings → Custom Code). | Sí |
| 03-llms.txt | Opcional. Framer no sirve archivos sueltos en la raíz; solo si lo admite tu plan o mediante redirect. Prioridad baja. | Sí |
| 04-titles-and-descriptions.csv | Framer → cada página → Page Settings → SEO (título y descripción), en cada idioma (Localization). | Sí |
| 05-copy-and-offsite.md | Cambios de texto en Framer y en perfiles externos. | Sí |

## TO CONFIRM (no se ha incluido nada que no esté verificado)
- Apellido de la fundadora para `Person.name` (en la web solo aparece "Victoria").
- Si existe una página de empresa de LinkedIn o una ficha de Google Business Profile: añadir sus URL a `sameAs`.
- Dirección postal: solo si quieres mostrarla (como empresa de área de servicio puedes no hacerlo). Por ahora solo va `addressLocality: Altea`.
- Si el teléfono +34 611 593 080 debe publicarse visiblemente (hoy solo aparece en el enlace de WhatsApp y en el schema).

## Verificación
1. https://search.google.com/test/rich-results con la home y una página de servicio: sin errores.
2. https://validator.schema.org con la home.
3. Ver código fuente: un único `<title>` distinto en cada página.

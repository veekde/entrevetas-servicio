# Auditoría SEO — hittoagency.com
*11 de diciembre de 2026 · 16 URLs (8 EN + 8 ES)*

## 1. Veredicto

**Puntuación SEO: 54/100.** Tipo de negocio: agencia de servicios locales (marketing digital, área de servicio en la Costa Blanca), bilingüe.

La base técnica es sólida: HTTPS, canonicals, hreflang recíproco, sitemap y carga rápida. Lo que frena a la web es lo que Google lee en cada página: 10 de las 16 URLs comparten título y descripción, 12 no tienen H1 y la home en móvil tampoco lo tiene. Además, la biografía de Victoria, que es tu mayor prueba de experiencia, desaparece cuando carga la página.

**La palanca más grande:** arreglar los títulos, descripciones y H1 en Framer y recuperar la sección "Quién está detrás". Es una tarde de trabajo y afecta a todas las páginas.

**Los 3 principales bloqueos:**
1. Metadatos duplicados y H1 ausentes (On-Page 42/100).
2. Biografía de la fundadora invisible y página de proyectos vacía (Contenido 48/100).
3. Ninguna presencia fuera de la web: sin Google Business Profile confirmado, sin directorios y sin página de empresa en LinkedIn (IA 38/100).

## 2. Cobertura y limitaciones

| Elemento | Estado |
|---|---|
| URLs analizadas | 16 de 16 del sitemap (HTML completo) |
| Render con navegador | Sí: Chromium, en desktop 1366px y móvil Pixel 7 (capturas en `screenshots/`) |
| Scripts de rastreo de claude-seo | **No**: el contenedor en la nube no tiene DNS directo y las protecciones del plugin lo bloquean. Lo sustituí por curl + Playwright con los mismos criterios. |
| Google Search Console / GA4 | No disponible: no hay posiciones ni tráfico reales |
| CrUX / PageSpeed Insights | No disponible: el rendimiento es solo de laboratorio, medido desde EE. UU. |
| DataForSEO / backlinks | No disponible |
| Redirección HTTP→HTTPS | No comprobada (el proxy solo admite HTTPS) |

## 3. Puntuación por categoría

| Categoría | Peso | Puntuación | Puntos | Resumen |
|---|---|---|---|---|
| SEO técnico | 22% | 72 | 15,8 | Base buena; la bio se pierde al hidratar; el locale `en-AU` es incorrecto |
| Calidad del contenido | 23% | 48 | 11,0 | Sin casos, sin blog, erratas |
| SEO on-page | 20% | 42 | 8,4 | Títulos duplicados, sin H1 |
| Schema | 10% | 45 | 4,5 | Existe pero es mínimo |
| Rendimiento (CWV) | 10% | 85 | 8,5 | LCP de laboratorio 0,2–1,3 s, CLS ≈ 0 |
| Preparación para búsqueda con IA | 10% | 38 | 3,8 | Sin entidad externa |
| Imágenes | 5% | 35 | 1,8 | ~80 % sin texto alternativo |
| **Total** | | | **53,8 → 54** | |

## 4. Oportunidades de palabras clave y preguntas
*Fuente: WebSearch. No hay volúmenes ni posiciones medidos, así que no se inventa ninguna cifra.*

| Palabra clave | Intención | URL destino | Dificultad estimada | Oportunidad |
|---|---|---|---|---|
| agencia marketing digital altea | Comercial | /es/ | Baja-Media | Alta |
| digital marketing agency altea | Comercial | / | Baja-Media | Alta |
| agencia marketing digital costa blanca | Comercial | /es/ | Media | Alta |
| digital marketing agency costa blanca | Comercial | / | Media | Alta |
| google ads agency costa blanca | Comercial | /services/paid-media-management | Media | Alta |
| web design costa blanca | Comercial | /services/web-design | Media | Alta |
| social media manager altea | Comercial | /services/social-media… | Baja-Media | Alta |
| diseño web altea | Comercial | /es/services/web-design | Baja-Media | Alta |
| gestión google ads alicante | Comercial | /es/services/paid-media… | Media | Media |
| meta ads agencia alicante | Comercial | /es/services/paid-media… | Media | Media |
| community manager benidorm | Comercial | /es/services/social-media… | Media | Media |
| agencia de publicidad benidorm | Comercial | /es/ | Media | Media |
| marketing consultant for expats spain | Comercial | / | Media | Media |
| cuánto cuesta una campaña de google ads | Informativa | artículo nuevo | Media | Media |
| meta ads o google ads qué elegir | Informativa | artículo nuevo | Media | Media |
| cómo medir resultados de marketing digital | Informativa | artículo nuevo | Media | Media |
| marketing para negocios turísticos costa blanca | Informativa | artículo nuevo | Media | Media |

**Preguntas sin respuesta en la web** (inferidas): ¿Cuánto cuesta una agencia? · ¿Cuánto invertir en Google Ads siendo un negocio local? · ¿Meta Ads o Google Ads? · ¿Cómo sé si mi marketing funciona? · ¿Qué incluye la gestión de redes sociales? · ¿Cuánto tardan en verse resultados? Son buen material para una sección de preguntas frecuentes en cada servicio.

## 5. Competidores y huecos de contenido

| | HITTO | ORGANIK MARKETING (Benidorm) | Arko Group (Benidorm) | Digital Spain (Costa Blanca) |
|---|---|---|---|---|
| Presencia en directorios (Sortlist/Clutch/GoodFirms…) | No | Sí | Sí | Sí |
| Casos publicados | No | — | — | — |
| Menciona municipios en la web | Solo en el schema | Benidorm / Costa Blanca | Benidorm | Altea, Benidorm |

Las búsquedas de "agencia + municipio" devuelven sobre todo **directorios y Google Maps**. Para competir ahí, la ficha de Google y los directorios pesan tanto como la web.

| Hueco | Prioridad |
|---|---|
| Casos de éxito con resultados | Alta |
| Página local "Agencia de marketing en Altea / Benidorm" | Alta |
| Guías: coste de Google Ads, Meta vs Google, medir resultados | Media |
| Marketing para turismo y hostelería en la Costa Blanca | Media |
| Preguntas frecuentes en las páginas de servicio | Media |

## 6. Preparación para búsqueda con IA y entidad externa

- **Crawlers de IA:** permitidos (robots.txt `Allow: /`). El contenido se sirve desde el servidor y se puede leer sin JavaScript.
- **llms.txt:** devuelve 404. Es opcional; hay un borrador en `fixes/03-llms.txt`.
- **Search & Entity Grounding Check (WebSearch Proxy), 11/12/2026:**

| Búsqueda | ¿Aparece HITTO? |
|---|---|
| agencia marketing digital Altea | No |
| digital marketing agency Costa Blanca Altea Benidorm | No |
| "HITTO Agency" Altea | No (no hay ningún resultado sobre la agencia) |

- **Consistencia de la entidad:** Instagram está enlazado en la web pero no en el schema. El schema enlaza un LinkedIn personal y no existe página de empresa. No encontré Google Business Profile. Contradicciones: locale `en-AU` frente a un negocio en España, y "dollar" frente a un mercado en euros.

## 7. Correcciones listas para pegar (todas en `fixes/`)

1. **Títulos y descripciones únicos** → `fixes/04-titles-and-descriptions.csv`. Ejemplo para la home ES: *"Agencia de Marketing Digital en Altea y Costa Blanca | HITTO"*.
2. **H1 por página** → la tabla está en `fixes/05-copy-and-offsite.md` §2.
3. **Recuperar la bio** → `fixes/05-copy-and-offsite.md` §1.
4. **JSON-LD ampliado** (Organization + Person + WebSite) → `fixes/01-organization-schema.jsonld`. Antes, revisa los puntos TO CONFIRM.
5. **Schema de servicios** → `fixes/02-service-schema.jsonld`.

## 8. Hallazgos por categoría

### SEO técnico (72)
- ✅ HTTPS con HSTS, HTTP/2, canonical propio en 16/16, hreflang recíproco en/es/x-default, 404 real, `hittoagency.com` → `www` con 308.
- **[Alto] La bio de la fundadora desaparece al cargar JavaScript.** Está en el HTML de `/about-us` y `/es/about-us` ("Hi, I'm Victoria… PepsiCo… MediaMarkt"), pero después de la hidratación de Framer no queda en el DOM, ni en 1366px, ni en 900px, ni en móvil.
- **[Medio] `en-AU` para un negocio en España.** Le dice a Google que el inglés es para Australia. Cámbialo a `en` (o `en-GB`) en Framer → Localization.

### Contenido (48)
- **[Alto]** `/projects` dice "Our first case studies are coming soon".
- **[Medio]** No hay blog ni contenido informativo: solo 8 páginas comerciales por idioma.
- **[Bajo]** Erratas: "Everything by writing", "Report that make sense", "Five steps" con un proceso de 4 pasos, "every dollar".
- **[Info]** Voseo en el español para el mercado de España (es una decisión de marca).

### On-page (42)
- **[Alto]** Home, About, Contact, Projects y Privacy comparten título y descripción en cada idioma (10/16 URLs).
- **[Alto]** No hay H1 en Servicios ×3, Contact, Projects ni Privacy (×2 idiomas). En móvil, el título de la home es un H2.
- **[Medio]** Los títulos de servicio tienen 18–29 caracteres y las descripciones 35–55, sin ubicación ni plataformas.

### Schema (45)
- **[Medio]** El `ProfessionalService` no tiene dirección, logo, email, fundadora ni Instagram. Faltan los tipos WebSite y Service.

### Rendimiento (85)
- ✅ LCP de laboratorio 0,2–1,3 s y CLS ≤ 0,001.
- **[Bajo]** El HTML pesa 250–430 KB por las variantes de Framer. Falta comprobarlo en PageSpeed Insights (móvil).

### Imágenes (35)
- **[Medio]** En la home, 46 de las 55 imágenes visibles no tienen texto alternativo, incluido el logo.

### Complementario
- **Backlinks:** no medidos.
- **SXO:** en las búsquedas locales dominan los directorios y el mapa.
- **Móvil:** sin scroll horizontal; hero y botones de acción claros (ver `screenshots/home-mobile.png`).

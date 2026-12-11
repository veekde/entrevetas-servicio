# 05 — Texto y perfiles externos

## 1. Recuperar la sección "Who is behind the agency" / "Quién está detrás de la agencia"
El texto ya existe en Framer (está en el HTML del servidor), pero desaparece cuando carga la página, en todas las resoluciones. En Framer, abre la página **About Us** y revisa la sección "Who is behind the agency":
- Comprueba que no esté marcada como **Hidden** en ningún breakpoint (Desktop / Tablet / Phone).
- Si es un componente con variantes, comprueba que la variante activa tenga el texto.
- Publica y verifica que en el navegador aparezca "PepsiCo" y "MediaMarkt" al hacer scroll.

## 2. Encabezados H1 (una por página, visible en móvil)
| Página | H1 propuesto (EN) | H1 propuesto (ES) |
|---|---|---|
| Home (móvil) | Usar el mismo H1 que en desktop: "Digital marketing with clear direction." (hoy en móvil es H2) | "Marketing digital con dirección clara" |
| Paid Media | Paid Media Management in Costa Blanca | Gestión de Paid Media en la Costa Blanca |
| Social Media | Social Media Strategy & Content | Estrategia y contenido para redes sociales |
| Web Design | Web Design That Converts | Diseño web que convierte |
| Contact | Let's Talk | Hablemos |
| Projects | Our Projects | Nuestros proyectos |
| Privacy | Privacy Policy | Política de privacidad |
En Framer: selecciona el título y en el panel de texto cambia la etiqueta a **Heading 1**. En la página About hay dos H1 en el HTML (variantes): deja solo uno.

## 3. Correcciones de texto detectadas
- About (EN): "Everything by writing" → "Everything in writing".
- About (EN): "Report that make sense" → "Reports that make sense".
- Home/About: "Five steps" pero el proceso muestra 4 pasos (01–04), y el método H-I-T-T-O tiene 5 letras, pero en la segunda "T" (Track) falta la letra. Unificar.
- Paid Media (EN): "every dollar spent" → "every euro spent" (negocio en España).
- Variante de inglés: el sitio usa ortografía británica ("Optimise") pero la etiqueta de idioma es `en-AU`. Ver punto de hreflang en el informe.
- Español: el texto usa voseo ("vos", "identificás"). Si el público objetivo es la Costa Blanca, valora usar "tú" (decisión de marca, no error técnico).

## 4. Perfiles externos (entidad)
La búsqueda de "HITTO Agency Altea" no devolvió ningún resultado sobre la agencia. Acciones:
- **Google Business Profile**: crear o verificar la ficha como empresa de área de servicio (Altea + municipios de `areaServed`), categoría "Agencia de marketing", con la web, el teléfono y el horario L–V 09:00–17:30.
- **LinkedIn**: crear una página de empresa "HITTO Agency" (hoy solo se enlaza el perfil personal) y añadirla a `sameAs`.
- **Instagram** (@hitto.agency): en la bio, poner "Agencia de marketing digital · Altea, Costa Blanca" y el enlace https://www.hittoagency.com/.
- Directorios: Clutch, Sortlist, DesignRush y el directorio de agencias de SE Ranking ya listan agencias de la zona; dar de alta HITTO con el mismo nombre, URL y descripción.

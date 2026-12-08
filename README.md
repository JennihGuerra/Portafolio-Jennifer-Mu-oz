# Portafolio — Jennifer Muñoz | UX/UI & Product Designer

Portafolio profesional construido con HTML5, CSS3 y JavaScript vanilla (sin frameworks ni build). Se publica en **Vercel** como sitio estático.

## Estructura

```
├── index.html                  # Inicio, Sobre mí, Proyectos, Proceso, IA en mi proceso, Habilidades, Contacto
├── 404.html
├── css/
│   ├── style.css               # Estilos generales, modo claro/oscuro, responsive
│   ├── project-detail.css      # Componentes compartidos de los casos de estudio
│   └── proyecto-N-theme.css    # Tema propio de cada caso de estudio
├── js/
│   └── script.js               # Menú, modo oscuro, animaciones, modales, formulario
├── proyectos/
│   ├── proyecto-1.html         # Vibra — rediseño de flujo de compra (ticketing)
│   ├── proyecto-2.html         # Óptica Erredos — experiencia digital para una óptica local
│   ├── proyecto-3.html         # Medical 360 — MVP de agendamiento médico (Fase 2 en construcción)
│   └── proyecto-4.html         # Sin enlaces por ahora (no se muestra en el portafolio)
├── maqueta-erredos/            # Maqueta v1 de Óptica Erredos (sitio Astro compilado)
├── maqueta-erredos-final/      # Maqueta final de Óptica Erredos (sitio Astro compilado)
├── assets/
│   ├── cv-jennifer-munoz.pdf   # CV descargable desde el inicio
│   └── img/                    # Imágenes del sitio y de los casos (img/erredos/ para Erredos)
├── vercel.json                 # Configuración de Vercel (headers de seguridad)
└── netlify.toml                # Configuración equivalente para Netlify (respaldo)
```

## Publicación (Vercel)

El repositorio está conectado a Vercel: cada push a `main` publica el sitio automáticamente.

- Framework preset: **Other** · sin build command · directorio raíz `./`.
- `vercel.json` aplica `X-Frame-Options: DENY` a todo el sitio, salvo las maquetas de Erredos y los prototipos de Vibra (`SAMEORIGIN`), que se muestran dentro de iframes del propio portafolio.

## Cómo editar

- **Textos del inicio:** `index.html`, organizado por secciones con comentarios `<!-- ============ SECCIÓN ============ -->`.
- **Casos de estudio:** `proyectos/proyecto-N.html` + su tema en `css/proyecto-N-theme.css`.
- **CV:** reemplazar `assets/cv-jennifer-munoz.pdf` manteniendo el mismo nombre.
- **Maquetas de Erredos:** son la versión compilada del proyecto Astro, con rutas relativas para funcionar dentro de una subcarpeta. Para actualizarlas, volver a compilar el proyecto y reemplazar la carpeta correspondiente.

## Formulario de contacto

Envía los mensajes con **Formspree**. El `action` del formulario en `index.html` apunta a `https://formspree.io/f/<ID>`; reemplazar `TU_ID_FORMSPREE` por el ID del formulario creado en formspree.io.

## Modo oscuro

El sitio carga en modo claro. El botón sol/luna alterna el tema y la preferencia se guarda en el navegador de cada visitante.

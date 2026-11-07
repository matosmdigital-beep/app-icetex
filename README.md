# App Icetex

App móvil de pagos y seguimiento de crédito educativo para ICETEX.

## Diseño

Wireframes en Figma: [App pago icetex](https://www.figma.com/design/SJWNpuAnuMR7TfKcyTuVXJ/App-pago-icetex?node-id=402-55)

Flujos cubiertos: sign up / login, perfil de usuario, dashboard, estado del crédito, medio de pago.

## Prototipo navegable

`prototipo/index.html` es el prototipo navegable del flujo completo (ingreso, registro, inicio, estado del crédito, historial y pago de cuota o abono a capital), construido desde los wireframes HF v2 y los Styleguides del archivo de Figma [App Icetex](https://www.figma.com/design/Hhrvo9CzBq7loYFvrwYeSh/App-Icetex). Incluye ajustes de flujo y de accesibilidad (WCAG 2.1 AA), documentados en el reporte UX/UI del proyecto en Notion.

Es un solo archivo autocontenido: se abre con doble clic, sin servidor.

## Stack

HTML/CSS/JS plano + [Alpine.js](https://alpinejs.dev) (vía CDN) como PWA. Sin build tools ni frameworks pesados.

## Estructura

```
index.html            Login
signup.html            Crear cuenta
dashboard.html          Inicio
estado-credito.html      Estado del crédito
medio-pago.html          Medio de pago
perfil.html              Perfil usuario
css/styles.css           Estilos compartidos
js/app.js                Registro del service worker
manifest.json, sw.js      Configuración PWA
icons/icon.svg            Ícono de la app (placeholder, reemplazar por assets de Figma)
```

## Correr localmente

El service worker requiere servir los archivos por HTTP (no funciona con `file://`). Cualquier servidor estático sirve, por ejemplo:

```
npx serve .
```

o la extensión "Live Server" de VS Code.

## Estado

Scaffold inicial creado — pantallas con estructura y datos de ejemplo, sin diseño final aplicado. Repo privado por ahora; se hará público cuando el proyecto esté listo para portafolio.

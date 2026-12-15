# ESTACIÓN HIT — Reproductor web

Reproductor web adaptable para escuchar **ESTACIÓN HIT** en vivo desde celulares, tablets y computadoras.

## Características

- Reproductor de audio con controles de reproducción y volumen.
- Identidad visual de ESTACIÓN HIT.
- Acceso directo a WhatsApp para comunicarse con la radio.
- Integración con Media Session API para mostrar la emisora y ofrecer controles multimedia en dispositivos y navegadores compatibles.
- Configuración PWA para instalar la página como aplicación en dispositivos compatibles.
- Service Worker para guardar la estructura básica de la aplicación y permitir que la página cargue con conectividad limitada.

## Archivos del proyecto

```text
├── index.html       # Página, diseño y lógica del reproductor
├── manifest.json    # Nombre, iconos y configuración de instalación PWA
├── sw.js            # Service Worker y caché de archivos de la aplicación
└── README.md        # Esta documentación
```

## Publicación

1. Subí los cuatro archivos a la misma carpeta del sitio.
2. Asegurate de que el archivo principal se llame exactamente `index.html`.
3. Publicá el sitio mediante HTTPS. Los Service Workers y la instalación PWA requieren un contexto seguro (HTTPS; localhost sirve para pruebas).
4. Abrí la página y aceptá la opción de instalar cuando el navegador la ofrezca.

Si ya había una versión anterior instalada, puede ser necesario cerrar la aplicación y volver a abrirla para que tome la nueva configuración.

## Reproducción en segundo plano

El reproductor utiliza la Media Session API para informar el nombre de la emisora y registrar controles de reproducir, pausar y detener cuando el navegador los admite.

La reproducción en segundo plano depende del navegador, del sistema operativo, de la conexión y de la disponibilidad del servidor de streaming. Una página web no puede garantizar que todos los teléfonos mantengan el audio activo en cualquier circunstancia. El Service Worker guarda archivos de la página, **no** almacena ni reproduce la transmisión de radio sin conexión.

## Contacto

El botón de WhatsApp abre una conversación con el número configurado en el reproductor.

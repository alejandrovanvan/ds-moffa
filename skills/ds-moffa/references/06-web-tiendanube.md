# Web Tiendanube

La tienda está montada sobre un **template de Tiendanube**: tiene recursos propios que no salen del manual (Tenor Sans, esquinas redondeadas de 24px). No se pelea con el template; se lo ordena alrededor de la marca.

## Lo que ya está alineado

- Fondo `web-fondo` (#171717), prácticamente igual a `negro-moffa`: la tienda vive en el **tema oscuro**.
- Logotipo blanco centrado en el encabezado.
- Titulares en mayúsculas con un rótulo chico espaciado arriba (#HECHOAMANO, PRINCIPIOS).

## Reglas para lo que se diseña para la tienda

- **Banners de home:** usan `radio-foto` (24px) para calzar con las fotos de producto. Titular en Raleway o Tenor Sans, nunca las dos en el mismo banner.
- **Etiquetas sobre foto** ("Envío gratis", "Hecho a mano"): componente Etiqueta, en pastilla oscura.
- **Botones:** el template usa botones blancos con texto negro y `radio-boton-web` (3px). El componente Botón propone la misma lógica con la tipografía de marca.
- **Íconos y sellos** de la marca se pueden sumar en secciones de "cómo se hace" o "cuidados".

## Oportunidades detectadas

- **Selector de color:** hoy son más de 20 botones de texto ("Blanco", "Celeste", "Ladrillo") sin el color a la vista. Para un producto donde el color decide la compra, conviene mostrar **muestras** (componente Muestra) antes de agregar al carrito. Depende de lo que permita el template.
- **Mensajes de envío** coherentes en toda la tienda: un solo texto para el umbral de envío gratis.
- **Etiquetas de descuento:** que no aparezcan en "-0%" ni con precio comparativo "$0".

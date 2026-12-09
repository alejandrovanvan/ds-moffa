---
name: ds-moffa
description: DS - Moffa. Sistema de diseño y marca de Tienda Moffa (Lana Moffa y deco tejida a mano). Usalo SIEMPRE que haya que crear, diseñar, redactar, adaptar o revisar cualquier pieza de Moffa — placas y stories para redes, anuncios en Meta, banners o secciones de la tienda en Tiendanube, packaging, etiquetas, cintas, impresos o prompts para generar imágenes con IA — aunque no se nombre el sistema de diseño.
---

# DS - Moffa

Tienda Moffa: lana y objetos de deco tejidos a mano. Lema **#HechoParaHacer**, firma **#HechoAMano**, sello "Hecho a mano para tu hecho a mano". La marca es pura, primitiva, innovadora, suave y vegana.

## Reglas esenciales

1. **Color neutro.** La marca es `negro-moffa` (#161616), `blanco-moffa` (#f4f4f4), `gris-placa` y `gris-tejido`. El color lo pone el producto (fotos, muestras de lana), nunca la interfaz. Los `lana-*` son solo para muestras de producto.
2. **Tipografía.** Títulos y destacados en Raleway; preguntas, rótulos y datos en Roboto Mono; texto corrido en Roboto Condensed. Playfair Display solo en redes. Ink Bandits solo para la firma y una o dos palabras. Tenor Sans solo dentro de la tienda.
3. **Recta.** `radio-0` en piezas de marca; los radios grandes son del template web y van solo ahí.
4. **Un sello o el isologo por pieza**, nunca dos logos completos.
5. **Contraste 4.5:1.** `tinta` o `tinta-suave` sobre `fondo`, `superficie` o `gris-placa`. Sobre `gris-tejido`, solo texto blanco de 24px o más.
6. **Tokens por nombre** (`var(--tinta)`), nunca hex sueltos.
7. **Logos, sellos e íconos:** usar los SVG de `assets/`, nunca redibujarlos ni generarlos con IA.
8. **Tono:** voseo rioplatense, cercano, con humor; frases cortas, verbos concretos, signos de apertura (¿ ¡). Nada de jerga de marketing, tuteo neutro, exceso de emojis ni mayúsculas sostenidas.

## Qué abrir según la tarea

| Tarea | Abrir |
| --- | --- |
| Usar el logo o el isologo | `references/01-logo.md`, `assets/Logos/` |
| Elegir colores, temas, paleta de lanas | `references/02-color.md`, `tokens/tokens.css` |
| Combinar tipografías | `references/03-tipografia.md` |
| Sellos, íconos, texturas | `references/04-sellos-iconos-texturas.md`, `assets/Sellos/`, `assets/Iconos/`, `assets/Texturas/` |
| Placas, stories, destacados, anuncios Meta | `references/05-redes-y-anuncios.md`, `components/Placa/`, `components/Destacado/`, `components/TitularContorno/` |
| Tienda en Tiendanube | `references/06-web-tiendanube.md`, `components/Boton/`, `components/Etiqueta/`, `components/Muestra/` |
| Packaging e impresos | `references/07-packaging.md`, `components/Cinta/` |
| Prompts para imagen o video con IA | `references/08-generar-con-ia.md` |
| Dudas o decisiones abiertas | `references/09-pendientes.md` |
| Fuente original | `assets/Referencias/manual-moffa-2020.pdf` |

## Recursos

- `tokens/tokens.css` (variables y `@font-face` de Ink Bandits) y `tokens/tokens.json`.
- `components/bundle.css`: clases `mf-` de los componentes. Cada `components/<Nombre>/preview.html` muestra un ejemplo y abre directo en el navegador.
- `fonts/`: Ink Bandits Script, Sans y Extras. Raleway, Roboto Mono, Roboto Condensed, Playfair Display y Tenor Sans se cargan desde Google Fonts.
- Botón, Etiqueta y Muestra son **propuestas** basadas en la tienda actual, todavía sin validar.

## Checklist antes de entregar

- [ ] Solo neutros de marca en la interfaz; el color viene de la foto o del producto.
- [ ] Familias tipográficas en su uso correcto (Ink Bandits solo en la firma).
- [ ] Un solo sello o isologo, tomado de `assets/`.
- [ ] Esquinas rectas (salvo dentro de la tienda).
- [ ] Contraste 4.5:1 en todo texto que se lea.
- [ ] Copy en voseo, corto, con #HechoParaHacer o #HechoAMano cuando corresponda.

# Color

## Neutros de marca

La marca es **monocromática**. Los neutros oficiales salen de los archivos de logo actualizados:

| Token | Valor | Para qué |
|---|---|---|
| `negro-moffa` | #161616 | Logo, texto, fondos oscuros |
| `blanco-moffa` | #f4f4f4 | Logo y texto sobre oscuro, fondo claro |
| `gris-placa` | #e8e8e8 | Fondo de placas de redes, con textura clara |
| `gris-tejido` | #838688 | Fondo oscuro texturado (portadas, destacados) |
| `gris-guia` | #e6e7e6 | Cajas de especificación |
| `gris-linea` | #bcbebe | Filetes |

El manual 2020 usaba negro puro (#000000); se reemplaza por `negro-moffa`. El fondo de la tienda (`web-fondo`, #171717) es prácticamente el mismo negro.

## Temas

- **Claro** (por defecto): `fondo` = blanco-moffa, `tinta` = negro-moffa. Para placas, packaging y documentos.
- **Oscuro**: `fondo` = negro-moffa, `tinta` = blanco-moffa. Para portadas, anuncios y todo lo que convive con la web.

Usá siempre los tokens semánticos (`fondo`, `superficie`, `tinta`, `tinta-suave`, `borde`, `invertido-fondo`) para que una pieza cambie de tema sin rehacerse.

## Contraste

- `tinta` y `tinta-suave` cumplen 4.5:1 sobre `fondo`, `superficie` y `gris-placa` en los dos temas.
- `gris-tejido` con texto blanco da 3.6:1: solo títulos de 24px o más, nunca texto corrido.
- `marca-agua`, `borde` y `gris-linea` son decorativos: nunca para texto que haya que leer.

## Paleta de Lana Moffa

El color de Moffa lo pone **el producto**. Lana Moffa tiene **3 variables**: **Small** (12 colores), **Regular** (29) y **XL** (2). Valores muestreados de las cartas de color actualizadas (noviembre 2026). Los colores discontinuados no figuran: no se muestran ni se ofrecen.

| Color | Token | Hex | Small | Regular | XL |
|---|---|---|---|---|---|
| Blanco | `lana-blanco` | #ffffff | ● | ● |  |
| Gris claro | `lana-gris-claro` | #cdcdcd |  | ● |  |
| Gris perla | `lana-gris-perla` | #c5b8a8 | ● | ● |  |
| Beige | `lana-beige` | #bd9571 | ● | ● |  |
| Gris medio | `lana-gris-medio` | #58595d | ● | ● |  |
| Amarillo patito | `lana-amarillo-patito` | #fdf7c3 | ● | ● |  |
| Mostaza | `lana-mostaza` | #feb916 | ● | ● |  |
| Naranja | `lana-naranja` | #ff992a |  | ● |  |
| Ladrillo | `lana-ladrillo` | #ff451f |  | ● |  |
| Rojo | `lana-rojo` | #ff1a21 | ● | ● |  |
| Lila | `lana-lila` | #f0d3e9 | ● | ● |  |
| Rosa bebé | `lana-rosa-bebe` | #ffd3e4 | ● | ● | ● |
| Violeta | `lana-violeta` | #7d1495 |  | ● |  |
| Verde musgo | `lana-verde-musgo` | #8c9a77 | ● | ● |  |
| Verde agua | `lana-verde-agua` | #01c6bd | ● | ● | ● |
| Verde Benetton | `lana-verde-benetton` | #01a08a |  | ● |  |
| Verde oscuro | `lana-verde-oscuro` | #005325 |  | ● |  |
| Celeste bebé | `lana-celeste-bebe` | #9ee2f5 | ● | ● |  |
| Celeste | `lana-celeste` | #01a7e1 |  | ● |  |
| Azul Francia | `lana-azul-francia` | #1e3593 |  | ● |  |
| Fucsia flúo | `lana-fucsia-fluo` | #fe0074 |  | ● |  |
| Amarillo flúo | `lana-amarillo-fluo` | #e1ff01 |  | ● |  |
| Verde flúo | `lana-verde-fluo` | #01ff01 |  | ● |  |

### Bicolores (solo Regular)

Se muestran como círculo con **franjas verticales**, igual que en la carta.

| Bicolor | Franjas |
|---|---|
| Negro y dorado | `lana-negro` + `lana-dorado` |
| Amarillo y blanco | `lana-amarillo` + `lana-blanco` |
| Rojo y blanco | `lana-rojo` + `lana-blanco` |
| Rosa bebé y blanco | `lana-rosa-bebe` + `lana-blanco` |
| Verde agua y blanco | `lana-verde-agua` + `lana-blanco` |
| Celeste y blanco | `lana-celeste` + `lana-blanco` |

### Reglas

- Se muestran como **muestras** (componente Muestra): círculo con el nombre debajo, en mayúsculas.
- Nunca como color de fondo de interfaz, botones o texto. Los flúo, sobre todo, solo en la muestra o en la foto.
- El blanco y los colores muy claros (Amarillo patito, Lila, Rosa bebé) llevan el borde `borde-control` para que se vean sobre fondo claro.
- Las muestras en pantalla son aproximadas: la referencia final es la foto del producto.
- Cuando un color se discontinúa, se borra su token y se saca de la carta; no se muestra tachado.

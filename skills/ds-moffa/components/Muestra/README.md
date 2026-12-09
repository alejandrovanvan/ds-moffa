# Muestra

Propuesta. Círculo de color con el nombre debajo, para elegir el color de la lana antes de comprar (web) y para mostrar la carta de colores (redes, anuncios de catálogo, packaging).

- Colores: siempre desde los tokens `lana-*` (ver Color > Paleta de Lana Moffa), filtrados por la variable que se está vendiendo (Small, Regular o XL).
- Bicolores: franjas verticales de 4px alternando los dos tokens, igual que en la carta de colores.
- Estados: normal, seleccionado (anillo en `tinta` y nombre en negrita), sin stock temporal (40% de opacidad, no se puede elegir) y foco de teclado.
- Discontinuados: no se muestran. El estado "sin stock" es solo para faltantes que se van a reponer.
- El borde `borde-control` hace visibles el blanco y los colores claros sobre fondo claro.
- El nombre seleccionado se repite arriba del grupo, junto al rótulo "COLOR".

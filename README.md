# DS - Moffa

Sistema de diseño de **Tienda Moffa** (Lana Moffa y objetos de deco tejidos a mano) empaquetado como skill para Claude. Sirve para piezas de redes y anuncios en Meta, la tienda en Tiendanube, packaging e impresos, y como referencia para generar contenido con IA.

Proyecto personal de Alejandro Van Morlegan. Repo privado: `alejandrovanvan/ds-moffa`.

## Qué incluye

```
.claude-plugin/   plugin.json y marketplace.json
skills/ds-moffa/
  SKILL.md        reglas esenciales, qué abrir según la tarea y checklist
  references/     guías: logo, color, tipografía, sellos, redes, web, packaging, IA, pendientes
  assets/         logos, sellos, íconos y texturas (SVG/JPG) + manual 2020 en PDF
  fonts/          Ink Bandits Script, Sans y Extras
  tokens/         tokens.css y tokens.json
  components/     bundle.css (clases mf-) y un preview.html por componente
```

Componentes: Placa, Destacado, Titular en contorno, Cover, Cinta, Botón, Etiqueta y Muestra (estos tres últimos son propuestas sin validar).

## Cómo usarlo

- **Claude como marketplace (recomendado):** Plugins → Agregar → Agregar marketplace → `alejandrovanvan/ds-moffa`, con Sincronizar automáticamente activada. La primera vez pide Conectar GitHub (el repo es privado). Cada cambio que deba llegar sube la versión en `.claude-plugin/plugin.json`.
- **Claude (chat):** comprimir la carpeta `skills/ds-moffa/` y subirla en Personalización → Skills.
- **Claude Code:** copiar `skills/ds-moffa/` a `~/.claude/skills/`.
- **Diseño y desarrollo:** linkear `tokens/tokens.css` y `components/bundle.css`; los `preview.html` abren solos en el navegador (cargan las fuentes de Google desde internet).

## Fuentes

- Ink Bandits (Script, Sans, Extras) va en el repo **sin archivo de licencia**: por eso el repo es privado. No redistribuir sin confirmar la licencia.
- Raleway, Roboto Mono, Roboto Condensed, Playfair Display y Tenor Sans se cargan desde Google Fonts y no están en el repo.

## Mantenimiento

La fuente de verdad es el artefacto "DS - Moffa" en Claude. Para actualizar: bajar el zip del sistema, reemplazar el contenido de `skills/ds-moffa/`, anotar en `CHANGELOG.md` y hacer commit en GitHub Desktop.

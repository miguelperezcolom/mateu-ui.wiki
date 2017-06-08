# theming
- css variables
- overrides
- temas empaquetados
- herencia en cascada (default theme, packaged theme, site theme)

# layout
- theming
- responsive
- grid
- attached content
- equivalentes bootstrap -> semantic-ui

# pages (templates)
- homepage
- sticky menus
- fixed menu
- login form

# globals
- css reset
- site parameters

# elements
- button
  - emphasis
  - animated
  - labeled
  - icon
  - labeled icon
  - basic
  - inverted
  - groups
  - content (coditionals)
  - states (active, disabled, loading)
  - variations (social, size, floated, colored, compact, toggle, positive, negative, fluid, circular, vertically attached, horizontally attached)
  - group variations (vertical buttons, icon buttons, labeled icon buttons, mixed group, equal width, colored buttons, basic buttons, group sizes)
- container
  - to set max reasonable width based on the size of a user's screen
- divider
  - vertical
  - horizontal
  - variations (inverted, fitted, hidden, section, clearing)
- flag (españa, usa, ...)
- header
  - page header
  - content
  - icon
  - sub header
  - image
  - icon
  - states (disabled)
  - variations (dividing, block, attached, floating, text alignment, colored, inverted)
- icon
- image
  - image link
  - states (hidden, disable)
  - variations (avatar, bordered, fluid, rounded, circular, vertically aligned, centered, spaced, floated, size)
  - groups
- inputs
  - states (focus, loading, disabled, error)
  - variations (icon, labeled, action, transparent, inverted, fluid, size)
- label
  - image
  - pointing
  - corner
  - tag
  - ribbon
  - attached
  - horizontal
  - floating
  - content (detail, icon, image, link)
  - variations (circular, basic, colored, size)
  - groups (size, colored, tag, circular)
- list
  - types
  - bulleted
  - ordered
  - link
  - content (item, icon, image, link, header, description)
  - variations (horizontal , inverted, selection, animated, relaxed, divided, called, size)
  - content variations (vertically aligned, floated)
- loader
  - states (indeterminate, active, disabled)
  - variations (inline, inline center, size, inverted)
- rail
  - internal
  - dividing
  - variations (attached, close, size)
- reveal
  - fade
  - move
  - rotate
  - content (visible, hidden)
  - states (active, disabled)
  - variations (instant)
- segment
  - types (segment, raised, stacked, piled, vertical segment)
  - groups (segments, nested segments, horizontal segments, raised segments, stacked segments, piled segments)
  - states (disabled, loading)
  - variations (inverted, attached, padded, compact, colored, emphasis, circular, clearing, floated, text alignment, basic)
- step
  - groups (seps, ordered, vertical)
  - content (description, icon, link)
  - states (active, completed, disabled)
  - variations (stackable, fluid, attached, evenly divided, size)

# collections
- breadcrumb
  - content (divider, section, link)
  - states (active)
  - variations (size)
- form
  - content (field, fields, text area, checkbox, radio checkbox, dropdown, multiple select, html select, message)
  - states (loading, success, error, warning, field error, disabled field, read-only field)
  - form variations (size, equal width, inverted)
  - field variations (inline, width, required)
  - group variations (evenly divided, grouped fields, equal width, inline)
- grid
  - estructura históricamente utilizada para alinear espacios negativos en diseños
  - columnas (deben expresar su ancho en proporción al ancho total disponible para la fila (16 unidades))
  - filas (grupos de columnas alineadas horizontalmente)
  - gutters (espacios entre columnas. mejoran la legibilidad proveyendo espacio negativo entre los elementos de la página. Si tamaño es constante independientemente del ancho del grid o de cuantas columnas hay en la fila. Para incrementar el ancho se puede utilizar la variante **relaxed grid**)
  - negative margins (para que la primera y la última columna se alinean con el contenido fuera del grid. Para evitarlo se puede utilizar la variación **padded grid**)
  - page grids (los grids son fluidos y se cogen al ancho máximo disponible. Los containers están diseñados para limitar el contenido de la página a un ancho máximo razonable en función del tamaño de la pantalla del usuario. Los page grids se utilizaban también para limitar el ancho. Deprecated!)
  - columnas (automatic flow (la mayoría de los grids no necesitan especificar filas. El contenido fluirá a la siguiente fila cuando todas las columnas del grid se han utilizado en la fila actual), column content (puesto de las columnas utilizan padding para crear gutters, el estilo del contenido no se puede aplicar directamente a las columnas, sino a los elementos dentro de las columnas)), column widths
  - rows (grouping, clearing content (para variaciones **floated**), special grids (como **divided** o **celled** necesitan filas para aplicar el formato correctamente))
  - varying grids (nesting grids (grids dentro de grids), colored (solo si no es padded grid), automatic column count (equal width es útil cuando no conocemos de antemano el nº de columnas), centering content (usable si una fila no ocupa las 16 columnas del grid), significant word order (Left floated right aligned column)))
  - responsive grids (containers (se pueden utilizar junto con un grid para ajustar los contenidos de una página), stackable (apilará automáticamente las filas en una única columna cuando estemos en un dispositivo móvil), reverse order (permite invertir el orden de las columnas según el dispositivo), doubling (doblará el ancho de las columnas en cada salto de dispositivo), manual tweaks (se puede especificar el ancho de las columnas por dispositivo)) 
- menu
  - un menú visualiza acciones de navegación agrupadas
  - types (menu, secondary menu (para restar importancia a sus contenidos), pointing (un menú puede apuntar para mostrar su relación con un contenido cercano), tabular, text, vertical menu, pagination)
  - content (header, text, input, button, link item, dropdown item, popup menu (para grandes menús), search, menu, sub menu)
  - states (hover, down, active)
  - variations (fixed (fijado a un lado de su contexto), stackable (se puede apilar en móviles), inverted, colored, icons, labeled icon, fluid (toma el ancho de su contenedor), compact (ocupa solo el espacio necesario), evenly divided (mismo espacio para cada item), attached, size
  - items variations (fitted (elimina el padding, vertical u horizontalmente), borderless)     
- message
  - types (message, list message, icon, dismissable block)
  - states (hidden, visible)
  - variations (floating (sobre el contenido con el que está relacionado), compact, attached, warning, info, positive/success, negative/error, colored, size)
- table
  - types (table, definition, structured)
  - states (positive/negative)
  - cell states (error, warning, active, disabled)
  - variations (single line, fixed, stacking, selectable row, selectable cell, vertial alignment, text alignment, striped, celled, basic, colapsing cell, column count, column width, collapsing, colored, inverted, sortable, full-width header/footer, padded, compact, size)

# views

- advertisement
  - types (ad, common units, mobile, rectangle, button, skyscraper, banner, leaderboards, panorama, netboard)
  - variations (centered, test)
- card
  - types (card, cards (a group of cards)
  - content (content block, image, header, metadata, link, buttons, approval, description, extra content)
  - variations (fluid card, centered card, raised card, link card, floated content, text alignment, colored, column count, stackable, doubling)
- comment
  - types (comments)
  - content (avatar, metadata, actions, reply form)
  - states (collapsed)
  - variations (threaded, minimal)
- feed
  - types (feed)
  - content (label, date, additional information)
  - variations (size)
- item
  - types (items)
  - content (image, content, header, metadata, link, description, extra content, rating)
  - variations (divided, relaxed, link item, vertical allignment, floated content)
- statistic
  - types (statistic, statistic group)
  - content (value, label)
  - variations (horizontal statistic, colored, inverted, evenly divided, floated, size)

# modules
 




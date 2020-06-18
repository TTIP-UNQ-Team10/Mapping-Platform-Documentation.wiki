![Diagrama Caso De Uso](https://github.com/TTIP-UNQ-Team10/Mapping-Platform-Documentation/blob/master/assets/CasoDeUsoEntrega4.png)

##### Referencias:
- Verde: Nuevo caso de uso.
- Amarillo: Caso de uso modificado.
- Blanco: Caso de uso existente.

##### Roles
Existen 2 tipos de roles en el sistema: El **_Usuario Administrador_** y el **_Usuario Público_**.

# Casos de uso

## Mapa de necesidades

### Objetivo
Visualizar y/o filtrar las necesidades cargadas en el mapa.

### Escenario
- El usuario público visualiza las necesidades cargadas en el mapa, así como también las categorías disponibles para filtrar el mapa.
- El usuario público filtra lo que se visualiza en el mapa por alguna de las categorías disponibles.

### Post-condición
- Las necesidades cargadas se visualizan en el mapa.
- El sistema filtra el mapa de necesidades por esa categoría, si ésta es válida.

## Actualización de Categorías

### Objetivo
Crear, modificar, eliminar y visualizar las categorias de las necesidades de mapeo.

### Pre-condición
El usuario administrador debe estar autenticado en el sistema.

### Escenario
- El usuario administrador se loguea en el sistema.
- El usuario administrador completa los datos necesarios para crear una categoría.
- El sistema crea una categoría.

### Post-condición
Se visualiza el estado de las categorías en el listado.

## Actualización de Tipos de Necesidad

### Objetivo
Crear, modificar, eliminar y visualizar los tipos de necesidad disponibles.

### Pre-condición
El usuario administrador debe estar autenticado en el sistema.

### Escenario
- El usuario administrador se loguea en el sistema.
- El usuario administrador completa los datos necesarios para crear un tipo de necesidad.
- El sistema crea un tipo de necesidad.

### Post-condición
Se visualiza el estado de los tipos de necesidad en el listado.

## Actualización de Necesidades

### Objetivo
Crear, eliminar y visualizar los mapeos de necesidades.

### Pre-condición
Si el usuario es administrador, debe estar autenticado en el sistema.

### Escenario
- El usuario (público o administrador) completa los datos necesarios para crear una necesidad a mapear.
- El usuario (público o administrador) interactúa con el mapa para generar el mapeo de la necesidad.
- El sistema crea y mapea la necesidad.

### Post-condición
Se visualiza en el mapa público las necesidades creadas y existentes.

## Personalización de estilos

### Objetivo
Permitirle al usuario administrador personalizar el sistema.

### Pre-condición
El usuario administrador debe estar autenticado en el sistema.

### Escenario
- El usuario administrador ya autenticado modifica la paleta de colores del sistema.
- El sistema se actualiza con esa paleta de colores modificada.

### Post-condición
Se visualiza el sistema personalizado tanto para el administrador como para el usuario público.
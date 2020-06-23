**Kintun** está desarrollada en 2 módulos:

- **Backend:** A través de una API maneja la lógica de las necesidades de mapeo y provee la información necesaria a la plataforma. Construida con el framework ***NodeJs*** y con ***Typescript*** como lenguaje. También se utilizan las siguientes tecnologías:
  - ***TypeORM*** para el mapeo del modelo de datos a la BD.
  - ***MySQL*** como motor de base de datos.
  - ***Docker*** como contenedor de la base de datos.
  - ***Mocha*** para el desarrollo de tests unitarios.
 
- **Frontend:** Tenemos un cliente desarrollado en ***ReactJs*** con ***React-Hooks*** y ***Javascript*** como lenguaje que consume la API para generar los mapeos, y contiene los estilos personalizables para cada cliente. Se utilizan las siguientes tecnologías:
  - ***Leaflet*** para el renderizado de los mapas.
  - ***CSS*** para el estilo de las pantallas.
  - ***Bootstrap*** para complementar los estilos.
  - ***Jest*** para el desarrollo de tests unitarios.
  
## Diagrama de arquitectura
![Diagrama de Arquitectura](https://github.com/TTIP-UNQ-Team10/Mapping-Platform-Documentation/blob/master/assets/DiagramaArquitectura.png)
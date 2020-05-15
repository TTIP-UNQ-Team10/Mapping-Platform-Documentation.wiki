## Arquitectura
**Kintun** está desarrollada en 2 módulos:

- Backend: A través de una API maneja la lógica de las necesidades de mapeo y provee la información necesaria a la plataforma. Construida con el framework ***NodeJs*** y con ***Typescript*** como lenguaje.
 Se utilizan las siguientes tecnologías:
  - ***TypeORM*** para el mapeo del modelo de datos a la BD.
  - ***MySQL*** como motor de base de datos.
  - ***Docker*** como contenedor de la base de datos.
  - ***Mocha*** para el desarrollo de unit tests.
 
- Frontend: Tenemos un cliente desarrollado en ***ReactJs*** que consume la API para generar los mapeos, y contiene los estilos personalizables para cada cliente.
Se utilizan las siguientes tecnologías:
  - ***ReactJs*** para el manejo de las pantallas.
  - ***Leaflet*** para el renderizado de los mapas.
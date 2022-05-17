El esquema de la base de datos actual sería el siguiente:
![Modelo de BBDD](https://user-images.githubusercontent.com/94758533/168825334-6b60cbca-8084-4a86-90bd-a3314b69793a.png)
Al tener que ser una base de datos relacional, la tabla persona está como la central, educación, experiencia_laboral, skill y proyecto se relacionan de una (persona) a muchas (las otras) y la tabla provincia se relaciona de una (esa) a muchas (persona).

La tabla persona_usuario funciona como una tabla para conectar las tablas persona y usuario (esto se hace directamente en la base de datos, no hay API para hacerlo). Las tablas usuario y rol estan conectadas por la tabla usuario_rol, para crear los perfiles de usuario y administrador.

La tabla skill_tipo se relaciona de una (esa) a muchas (skill).
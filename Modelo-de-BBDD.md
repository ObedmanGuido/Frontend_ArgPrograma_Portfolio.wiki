El esquema de la base de datos actual sería el siguiente:
![Modelo de BBDD](https://user-images.githubusercontent.com/94758533/170799054-faefa3fb-be55-439d-aeae-63aeda23c92f.png)
Al tener que ser una base de datos relacional, la tabla persona está como la central, educación, experiencia_laboral, skill y proyecto se relacionan de una (persona) a muchas (las otras) y la tabla provincia se relaciona de una (esa) a muchas (persona).

La tabla persona_usuario funciona como una tabla para conectar las tablas persona y usuario (esto se hace directamente en la base de datos, no hay API para hacerlo). Las tablas usuario y rol estan conectadas por la tabla usuario_rol, para crear los perfiles de usuario y administrador.

La tabla skill_tipo se relaciona de una (esa) a muchas con skill, también educación_tipo y educación_estado se relacionan de una (esas) a muchas con educación.
# Profundización — Sistema de películas

Alumno: Lucas Omar Roldán — 7.º 12

Repositorio: https://github.com/lucasroldan030608-a11y/sistemas-computacionales-peliculas

Hice 3 modificaciones, una por contenido:

## 1. Cruce de tablas

Archivo: `cartelera.php`

Antes en la cartelera se veía el número del director, el id, y eso no se entiende. Con un JOIN uní la tabla `peliculas` con la tabla `directores` usando `director_id`, y ahora se ve el nombre del director.

## 2. Consulta preparada

Archivo: `cartelera.php`

Antes el buscador metía el texto directo en la consulta, y eso es inseguro. Ahora uso `mysqli_prepare` con un signo de pregunta `?` y el dato va separado con `bind_param`. Así la búsqueda es más segura, porque el dato no se mezcla con la consulta.

## 3. Contraseñas

Archivo: `procesar-login.php`

Antes la clave se comparaba en texto plano, tal cual estaba guardada. Ahora uso `password_verify`, que verifica la clave contra el hash guardado, sin mostrar la clave real. Para eso la clave primero se guarda con `password_hash`.

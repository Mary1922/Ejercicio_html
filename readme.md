🍞 Proyecto Web: Recetas de Torrijas

Este proyecto consiste en la creación de una página web básica utilizando HTML y CSS para mostrar distintas recetas de torrijas de forma visual, moderna y adaptada a móviles.

Está pensado como un primer proyecto para aprender desarrollo web desde cero.

📁 1. Estructura del proyecto

Para empezar, necesitas crear una carpeta con estos archivos:

/proyecto-torrijas
│── index.html
│── style.css
│── torrija.jpg
index.html → contiene la estructura de la página
style.css → contiene los estilos (colores, diseño, animaciones)
torrija.jpg → imagen que se muestra en el encabezado
🌐 2. ¿Qué es HTML?

HTML (HyperText Markup Language) se utiliza para crear la estructura de una página web.

Ejemplo:

Títulos → <h1>
Párrafos → <p>
Listas → <ul>, <ol>
Imágenes → <img>
🧱 3. Estructura básica del archivo HTML

Tu archivo empieza así:

<!DOCTYPE html>
<html lang="es">

Esto indica:

Que es un documento HTML5
Que el idioma es español
🔹 3.1 La sección <head>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Recetas de Torrijas</title>

Aquí defines:

charset="UTF-8" → permite usar tildes y caracteres especiales
viewport → hace que la web se adapte a móviles
title → el nombre que aparece en la pestaña del navegador
🎨 4. Estilos dentro del HTML

Dentro del <style> has añadido CSS:

body {
    background-color: #F3E5AB;
}

Esto define:

Color de fondo vainilla
Tipografía
Espaciado
🎨 5. ¿Qué es CSS?

CSS (Cascading Style Sheets) sirve para dar estilo a la web:

Colores
Tamaños
Diseño
Animaciones
🧁 6. Diseño de la página
🔹 6.1 Encabezado (header)
<div class="header">
    <h1>🍞Recetas de Torrijas</h1>
    <img src="torrija.jpg">
</div>

Aquí:

<h1> es el título principal
<img> muestra una imagen
.header agrupa ambos elementos
🔹 6.2 Contenedor de recetas
<div class="contenedor">

Este bloque contiene todas las recetas.

🔹 6.3 Cada receta

Cada receta está dentro de un div:

<div class="torrija-tradicional">

Incluye:

Título <h2>
Ingredientes <ul>
Pasos <ol>
Imagen <img>
📐 7. Diseño moderno con CSS
🔹 7.1 Grid (estructura automática)
.contenedor {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}

Esto permite:

Que las tarjetas se coloquen automáticamente
Adaptarse a pantallas grandes y pequeñas
🔹 7.2 Tarjetas (cards)
.contenedor div {
    background: #fff8e7;
    border-radius: 15px;
}

Esto crea:

Tarjetas con fondo claro
Bordes redondeados
Sombra elegante
🔹 7.3 Efecto hover
.contenedor div:hover {
    transform: translateY(-8px);
}

Cuando pasas el ratón:

La tarjeta sube ligeramente
Se ve más interactiva
✨ 8. Animaciones
🔹 Aparición del título
@keyframes fadeIn

Hace que el título aparezca suavemente.

🔹 Aparición de las tarjetas
@keyframes slideUp

Hace que las recetas suban desde abajo al cargar.

📱 9. Diseño responsive (móviles)
@media (max-width: 600px)

Esto significa:

Se aplican estos estilos solo en pantallas pequeñas

Cambios:

Menos padding
Texto más pequeño
Diseño adaptado
🚀 11. Cómo ejecutar el proyecto
Guarda todos los archivos
Haz doble clic en index.html
Se abrirá en tu navegador
🎯 12. Qué has aprendido

Con este proyecto has aprendido:

Crear una web con HTML
Aplicar estilos con CSS
Usar diseño moderno (grid)
Añadir animaciones
Hacer una web responsive

👨‍🍳 Autor

Proyecto creado como práctica de desarrollo web básico.Todos los derechos, logos y artes visuales pertenecen a sus respectivos desarrolladores y marcas registradas. Se han utilizado bajo el concepto de **uso legítimo para fines académicos**.
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Página con Frames</title>
</head>
<frameset rows="100px,*" border="0">
    <!-- Frame superior para encabezado -->
    <frame src="header.html" name="encabezado" scrolling="no" noresize>

    <!-- Frame principal dividido en dos columnas -->
    <frameset cols="200px,*">
        <!-- Menú lateral -->
        <frame src="menu.html" name="menu" scrolling="auto" noresize>

        <!-- Área de contenido -->
        <frame src="inicio.html" name="contenido" scrolling="auto">
    </frameset>
</frameset>

<noframes>
    <body>
        Tu navegador no soporta frames. Por favor, actualízalo.
    </body>
</noframes>
</html>

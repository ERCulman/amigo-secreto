# Amigo Secreto

## Descripción
Amigo Secreto es una aplicación web que permite a los usuarios organizar un sorteo de "amigo secreto". Los usuarios pueden ingresar los nombres de los amigos en una lista y realizar un sorteo aleatorio para seleccionar un nombre, que posteriormente se muestra en pantalla. La aplicación incluye validación de entradas para asegurar que siempre se ingrese un  nombre a la lista y evitar campos sin información (nombres) y una interfaz sencilla para gestionar la lista de nombres.

## Funcionalidades
- **Agregar nombres**: Permite ingresar nombres en un campo de texto y añadirlos a una lista visible con el botón "Añadir".
- **Validación de entrada**: Si el campo está vacío, se muestra una alerta pidiéndole al usuario un nombre válido.
- **Visualizar lista**: Los nombres ingresados se muestran en una lista debajo del campo donde se ingresan los nombres.
- **Sorteo aleatorio**: Al hacer clic en "Sortear amigo", se selecciona aleatoriamente un nombre de la lista y se muestra en pantalla.

## Tecnologías utilizadas
- **HTML**: Estructura de la página.
- **CSS**: Estilos definidos en `style.css` para la interfaz.
- **JavaScript**: Lógica en `app.js` para ingresar nombres, manejar la lista, validaciones y sorteo.
- **Imágenes**: Íconos y banner en la carpeta `assets/`.


## Uso
1. Abre `index.html` en un navegador.
2. Ingresa un nombre en el campo de texto y haz clic en el botón **Añadir**.
3. Repite para agregar más nombres a la lista.
4. Haz clic en el botón **Sortear amigo** para seleccionar un nombre aleatoriamente.
5. Si intentas añadir un nombre vacío o sortear sin nombres, aparecerá una alerta con un mensaje de error.


## Autor
Desarrollado por Eduardo Culman como parte de un desafío de programación para implementar una aplicación de "Amigo Secreto" con JavaScript.
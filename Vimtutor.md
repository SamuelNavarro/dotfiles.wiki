# Cheat sheet para los comandos que tengo en mi cofiguración de VIM y Tmux

## Vim:
### Edición de texto:

- ```x``` para borrar el caracter sobre el cursor. 

### Mandatos:
- ```dw``` en modo Normal para borrar la palabra en el cursor. Incluye el espacio ```de``` no lo incluye. 
- ```d$``` borra hasta el final de la línea en la que está el cursor. 
 - Recordar: [número] - mandato - objeto
- ```u``` es para deshacer y ```U``` para dejar la línea entera a en su estado original. ```Ctrl + R``` es para deshacer lo deshecho.
- ```r``` remplazar. ```R```: Reemplazar más de un caracter. 
- ```p```: Pone texto borrado después del cursor. 
- ```cw```: Para cambiar una parte de la palabra. Empieza a cambiar desde donde tienes el cursor hasta el final de la palabra. 
 - Mandato change funciona igual que delete: [número] - mandato - objeto. ```cw``` palabra ```c$``` fin de la línea. 
 - `@:`: Nos sirve para repetir el último comando que se invocó. Muy útil para enviar código a jupyter qtconsole.  



#### Navegación
- ```Ctrl + g```: mostrar situación en el fichero y estado.
- ```G```: ir al final. [número de línea] + ```G``` regresar a esa línea. 
- ```/```: Buscar dentro del documento. ```n``` para buscar la otra coincidencia y ```N``` en dirección opuesta. 
- ```%```: Encuentra el paréntesis correspondiente.
#### Manejo de archivos 
- ```:!```: Para ejecutar un mandato externo. 
- ```:w```: escribe el archivo (o copia). Después puedes ejecutar cualquier comando del sistema (e.g. :!rm TEST)
- ```v```: entras en modo Visual. Después con el texto seleccionado puedes o bien, escribir el archivo (```w```) o borrar esas líneas. 
- ```:r FILENAME```: escribe el contenido de FILENAME en el archivo actual en la línea en la que te encuentres. También puedes ```:r !ls``` y escribirá el contenido del ls en el archivo.

- ```o```: Open command. Abre línea abajo del cursor en Insert. ```O``` Abre línea arriba del cursor en Insert mode. 

#### Escribir 
- ```w```: Te dirige al inicio de la siguiente palabra. ```e```: Te dirige al final de la siguiente palabra. 
- ```a```: Empiezas a escribir después del cursor. ```i```: Empiezas a escribir antes del cursor. ```A```: Empiezas a escribir al final de la línea. 
- ```y```: Copias el texto y p para pegarlo. 
  1. ```v``` Visual  mode. ```l$``` seleccionar hasta el final de la línea. ```j$```: ir hasta el final de la línea de abajo. => ```p```. ```yw``` copia una palabra. 

#### Extras
- ```:set ic```. En la búsqueda ignora mayúsculas por lo que *hola* regresa lo mismo que *HOLA*. ```:set noic```: Deshabilita la opción. ```:set hls is``` marca los resultados con colores y muestra resultados parciales. ```:set nohls nois```: Deshabilita la opción. Para ignorar mayúsculas en  una sóla búsqueda: ```/<búsqueda>\c```. 
  - 'ic': 'ignorecase'
  - 'is': 'incsearch' - Muestra resultados parciales. 
  - 'hls' 'hlsearch' - Highlight.
- ```Ctrl + w``` para navegar entre una y otra ventana?? (REVISAR).


## Tags.
```:tag <name>```: te manda a la definición. Dentro del código si utilizo ```Ctrl + ]``` te lleva a lo que está debajo de tu cursor. ```Ctrl + t``` regresas en donde estabas.  



# Revisar
https://github.com/junegunn/fzf.vim

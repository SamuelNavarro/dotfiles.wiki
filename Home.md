# Cheat sheet para los comandos que tengo en mi cofiguración de VIM y Tmux

## Vim:
### Edición de texto:

- ```x``` para borrar el caracter sobre el cursor. 

### Mandatos:
- ```dw``` en modo Normal para borrar la palabra en el cursor. Incluye el espacio ```de``` no lo incluye. 
- ```d$``` borra hasta el final de la línea en la que está el cursor. 
 - Recordar: [número] - mandato - objeto
- ```u``` es para deshacer y ```U``` para dejar la línea entera a en su estado original. ```Ctrl + R``` es para deshacer lo deshecho.
- ```r``` remplazar.
- ```p```: Pone texto borrado después del cursor. 
- ```cw```: Para cambiar una parte de la palabra. Empieza a cambiar desde donde tienes el cursor hasta el final de la palabra. 
 - Mandato change funciona igual que delete: [número] - mandato - objeto. ```cw``` palabra ```c$``` fin de la línea. 
#### Navegación
- ```Ctrl + g```: mostrar situación en el fichero y estado.
- ````Shift + g```: ir al final. [número] + ```Shift + g``` regresar a esa línea. 
- ```/```: Buscar dentro del documento. ```n``` para buscar la otra coincidencia y ```Shift + n``` en dirección opuesta. 
- ```%```: Encuentra el paréntesis correspondiente. 
- ```:!```: Para ejecutar un mandato externo. 
- 

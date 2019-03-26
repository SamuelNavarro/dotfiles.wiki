# CheatSheet de los comandos dado mi configuración

<Localleader> está en **,**.

- <F7>: Corre Flake8 en el archivo que esté abierto.
- `:color palenight` para cambiar el tema de color.
- `Goyo 120`: width.
- `Goyo 120x30`: Height and with.
- `Goyo 120x50%`: In percentage.
- `Goyo 50%+25%x50%-25%` With offsets.

### Vimwiki
- To do a quick start press <Leader>ww to go to your index wiki file. (This is in ~/vimwiki)


### NerdCommenter
1. `<leader>cc`: **Comment out the current line or text selected in visual mode.**
2. `<leader>cn`: **Same as cc but forces nesting.**
3. `<leader>c<space>`: Toggles the comment state of the selected line(s). If the topmost selected line is commented, all selected lines are uncommented and vice versa.
4. `<leader>ci`: **Toggles the comment state of the selected line(s) individually.**
5. `<leader>cs`: **Comments out the selected lines with a pretty block formatted layout.**
6. `<leader>cy`: Same as cc except that the commented line(s) are yanked first.
7. `<leader>cA`: **Adds comment delimiters to the end of line and goes into insert mode between them.**
8. `<leader>cu`: Uncomments the selected line(s).

### Vim-Fugitive
1. `:Gstatus`
2. `:Gcommit -m "message"`
3. `:Git [args]` Run an arbitrary git command.


## Consideraciones
El número de líneas: `max_line_length` se modificó en `~/.config/flake8`
Un buen tema también es [seoul256.vim](https://github.com/junegunn/seoul256.vim)



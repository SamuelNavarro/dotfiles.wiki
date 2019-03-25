# Información relevante para hacer **tex** files.

Se motivó por este ejemplo: https://castel.dev/post/lecture-notes-1/


## Herramientas que se utilizaron:
1. [Zathura](https://man.cx/zathura(1))
2. [Vimtex](https://github.com/lervag/vimtex)
3. latexmk
4. [UltiSnips](https://github.com/SirVer/ultisnips)



## UltiSnips

En cuanto a UltiSnips se tiene que utilizar también `Plugin 'honza/vim-snippets'` y luego en el .vimrc:

```
let g:UltiSnipsSnippetsDir = '~/.vim/bundle/ultisnips/'
let g:UltiSnipsSnippetDirectories=["CustomSnips", "UltiSnips"]
let g:UltiSnipsExpandTrigger="<c-j>"   
let g:UltiSnipsJumpForwardTrigger="<c-j>"
let g:UltiSnipsJumpBackwardTrigger="<c-k>"
let g:UltiSnipsListSnippets="<c-l>"
```

Se hizo un remap para no tener problemas con ycm.

Asimismo, la línea 
`let g:UltiSnipsSnippetDirectories=["CustomSnips", "UltiSnips"]` nos ayuda a especificar nuestros propios Snippets para diferentes proyectos. En este caso, puse algunos ejemplos en **CustomSnips**. Para archivos .tex


## VimTex CheatSheet

1. Compiling the document `<localleader>ll`
2. Open pdf viewer and/or do forward seraching with `<localleader>lv`
3. Stop the running compilation with `<localleader>ll` (or `<localleader>lk`).
4. To parse the log file for errors and warnings, `<localleader>le`
5. To clean aux files, press `<localleader>lc` (or `<localleader>lC` to remove pdf's.

First type this command: 

`cat > ~/.vimrc`


Then, copy and paste this into the terminal:

`" double-quotes are comments for the .vimrc file  `  
`set nocompatible  `  
`set nocp  `  
`set backspace=indent,eol,start  `  
`set term=xterm-256  `  
`syntax on  `  
`set hlsearch  `  
`set t_Co=8  `  
`set t_Sb=m  `  
`set t_Sf=m  `  
`hi Comment ctermfg=LightBlue  `

Hit CTRL+D to end the file. Cygwin should now operate like VIM should.

Finally, make vim the default editor of git:  
`git config --global core.editor "vim"`

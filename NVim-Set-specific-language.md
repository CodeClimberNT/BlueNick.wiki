Inside your neovim configuration folder:

**Windows**
```
%USERPROFILE%\AppData\Local\nvim
```

**Linux**
```
~/.config/nvim
```

If not present, create a `init.lua` file

Inside this file add the following command
```
vim.cmd("language en_US")
```
For other languages, change _**en_US**_ to your preferred locale

e.g.

If I wanted to set It in Italian, I would write `vim.cmd("language it_IT")` 

and so on

[source](https://vi.stackexchange.com/questions/14429/why-is-my-neovim-not-in-english-and-how-do-i-force-it-to-be)
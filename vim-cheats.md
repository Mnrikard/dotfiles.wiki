Vim:

| command          | action               | notes                        |
|------------------|----------------------|------------------------------|
| `:res[ize] 10`   | resize to 10 lines   |                              |
| `:resize +10`    | add 10 lines         |                              |
| `:resize -10`    | remove 10 lines      |                              |
| `:vert res 20`   | 20 cols              |                              |
| `Ctrl+n`         | cursor on next match | terryma/vim-multiple-cursors |
| `n\|`            | go to `n` column     |                              |
| `<C-]>`          | go to tag            |                              |
| `:cd %:p:h`      | current dir this file|                              |
| `:args **/*.txt` | open all text files  |                              |
| `<leader>fi`     | find implementations | OmniSharp                    |
| `<leader>ft`     | FindType             | OmniSharp                    |
| `<leader>fs`     | FindSymbol           | OmniSharp                    |
| `<leader>fu`     | FindUsages           | OmniSharp                    |
| `<leader>fm`     | FindMembers          | OmniSharp                    |
| `<leader>x`      | FixIssue             | OmniSharp                    |
| `<leader>fx`     | FixUsings            | OmniSharp                    |
| `<leader>tt`     | TypeLookup           | OmniSharp                    |
| `<leader>dc`     | Documentation        | OmniSharp                    |
| `<C-K>`          | Navigate Up          | OmniSharp                    |
| `<C-J>`          | Navigate Down        | OmniSharp                    |
| `cs<1><2>`       | Change Surround      | surround.vim                 |
| `ds<1>`          | Delete Surround      | surround.vim                 |
| `ysiw<1>`        | Surround word        | surround.vim                 |
| `yss<1>`         | Surround Line        | surround.vim                 |
| `v<select>S<1>`  | Visual surround      | surround.vim                 |


## Use Capital registers to append when yanking

## insert on multi lines

* `<C-q>` then select
* I
* type what you want
* `<Esc>`

## insert at the end of

* `<C-q>` then select multi lines
* $
* A
* Type what you want
* `<Esc>`

## Debugging:

```
set verbose = 9
:15verbose cmd
set verbosefile=/file/on/here
```

## DIFF:

```
	]c                  next change                               -------------------------
	[c                  previous change                           |   1   |   2   |   3   |
	do                  diff obtain                               |       |       |       |
	dp                  diff put                                  -------------------------
	:diffget N          get from buffer N (see diagram --> )      |           4           |
	:diffget local      get from buffer with "local" in the name  |                       |
	:%diffget local     get whole file from buffer like "local"   -------------------------
```

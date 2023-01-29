Code editing is the heard of a development environment. This Wiki page offers guidelines on the capabilities of Vim PyDE for code editing. 

# Code navigation and line numbering

Code navigation is according to Vim key usage, using the keys HJKL. In addition, Vim PyDE makes use of the relevant line numbering, so the user can easily jump from one line to another. That is, in Vim PyDE all lines except the one where the cursor is, are numbered by how many lines away are from the line of the cursor. For example, the lines immediately above and below the cursor line are numbered with "1", and the line numbering increases to both, top and down, directions. Something like:

    3      ....
    2      ....
    1      ....
    1234   This is the line where the cursor is, with line number "1234"
    1      ....
    2      ....
    3      ....

This style of line numbering has the advantage that one can jump to the line that they want by simply typing the relevant line number and then either J or K. For example, if one wants to go to the 12 line above, then they can press `12K`. 

This setting is controlled by the line 23 at the file [`vim_settings/general_settings.vimsettings`](https://github.com/dr-costas/vim_pyde/blob/5b06f46f7f743159b514619271a382de8498c547/vim_settings/general_settings.vimsettings#L23):

```vim
set relativenumber  					" Relative line numbers
```

# Auto-completion and documentation navigation

Auto completion is offered by [Pyright](https://github.com/microsoft/pyright) and its integration in the [CoC](https://github.com/neoclide/coc.nvim), [CoC-Pyight](https://github.com/fannheyward/coc-pyright). There are quite some settings to fine-tune your environment, and you can find all of those at the [CoC-Pyight](https://github.com/fannheyward/coc-pyright) GitHub page. To view which settings are those and how to change them, please refer to the corresponding Wiki page of this repo. 

In case where you missed the pop-up window of the auto-completion, you can bring it up again by using `Ctrl+Space`. This is set-up at the file [`/plugins_settings/coc.vimsettings`, line 40](https://github.com/dr-costas/vim_pyde/blob/5b06f46f7f743159b514619271a382de8498c547/plugins_settings/coc.vimsettings#L40). You can adjust it to taste if needed. You can navigate the auto-completion pop-up using the arrow keys. 

To view the documentation of methods, functions, or anything else, you can use `K` (i.e. capital "k"). This will bring up a pop-up window with the documentation of the symbol that is underneath your cursor. To navigate in the documentation, you can use `Ctrl+f` or `Ctrl+b`, if there is next page to go. All these are set-up at the same CoC settings file as above, and at [line 80](https://github.com/dr-costas/vim_pyde/blob/5b06f46f7f743159b514619271a382de8498c547/plugins_settings/coc.vimsettings#L80) for code documentation pop-up and at [line 59](https://github.com/dr-costas/vim_pyde/blob/5b06f46f7f743159b514619271a382de8498c547/plugins_settings/coc.vimsettings#L59) for pop-up navigation. 

# Goto capabilities

In Vim PyDE you can jump to definition, usage, type-definition and others. These are implemented by [CoC](https://github.com/neoclide/coc.nvim) and are defined in the file [`plugins_settings/coc.vimsettings`, line 71](https://github.com/dr-costas/vim_pyde/blob/5b06f46f7f743159b514619271a382de8498c547/plugins_settings/coc.vimsettings#L71). Specifically, you can: 

* Jump to **definition**, either in the same tab or in a new tab opened vertically. This is done with `gd` or `<leader>gd` (`<leader>` is the `,`, thus the latter is `,gd`).
* Jump to **type-definition**, either in the same tab or in a new tab opened vertically. This is done with `gy` or `<leader>gy` (`<leader>` is the `,`, thus the latter is `,gy`).
* Jump to **implementation**, either in the same tab or in a new tab opened vertically. This is done with `gi` or `<leader>gi` (`<leader>` is the `,`, thus the latter is `,gi`).
* Jump to **references**, either in the same tab or in a new tab opened vertically. This is done with `gr` or `<leader>gr` (`<leader>` is the `,`, thus the latter is `,gr`).

For the advanced users, there is always the jumping to bookmarks, but if you know what this is then you know and how to do it. 

# Reformatting

# Auto-import

# Linting 
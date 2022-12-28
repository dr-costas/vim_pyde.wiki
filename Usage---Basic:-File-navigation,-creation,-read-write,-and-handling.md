File navigation, creation, reading, writing, and handling is one of the essential components of a development environment. In this Wiki page there are the guidelines on how Vim PyDE can be used and expanded for the file related processes. 

# File navigation

File navigation is implemented through NERDTree. You can open/close NERDTree with `F1` and with `<leader>F1` you can turn on and off the auto-closing of NERDTree. That is, if NERDTree auto-close is on, then each time you open a file from NERDTree, NERDTree will close. 

To navigate in NERDTree, you can use the standard keys as in any section of Vim. You can also use the "fast-moving" by skipping a number of lines, like you would do in any buffer of Vim. For example, if you want to go up 10 lines in NERDTree, you can do `10k`. 

Files are opened with three different ways: 

1. By using `<CR>` (e.g. `Enter` key): This will open the selected file in the buffer that was selected before going to NERDTree
2. By using `s`: This will open the selected file in a new, vertical split buffer. By default the new vertically split buffer is opened at the far right side of the screen
3. By using `i`: This will open the selected file in a new, horizontally split buffer. By default, the new horizontally split buffer is opened at the top of the screen

# File creation

# File read/write

# Other file processes

## Creating directories

## Moving and renaming

## File preview



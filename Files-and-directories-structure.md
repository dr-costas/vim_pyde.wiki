Vim PyDE consists of different directories and files. There are three files in the Vim PyDE root directory and five directories. The files are: 

* `vimrc`
* `set_up_vim_pyde.py`
* `README.md`

and the directories are:

* `vim_settings`
* `templates`
* `plugins_settings`
* `plugins_directories`
* `other_files`

In this Wiki page there is the information for each of the above mentioned components of Vim PyDE, except the `README.md` file. 

# Files in root directory

## File `vimrc`

[`vimrc`](https://github.com/dr-costas/vim_pyde/blob/master/vimrc) consists of four major sections and these are, in order of appearance in the [`vimrc`](https://github.com/dr-costas/vim_pyde/blob/master/vimrc) file:

1. Directives that go on-top
2. Plugins definitions
3. General settings
4. Mappings and plugins settings

Each of the above sections consists at least one file. Sections are processed according to their order of appearance in [`vimrc`](https://github.com/dr-costas/vim_pyde/blob/master/vimrc) and each of the files in each section is also loaded according to its order of appearance. 

Below you can find the different sections of [`vimrc`](https://github.com/dr-costas/vim_pyde/blob/master/vimrc) along with explanations of what is each section about.

### Directives that go on-top

This section is meant for including files that are in the [`other_files`](https://github.com/dr-costas/vim_pyde/tree/master/other_files) directory and are not tracked by git. For example, one might want to define the python DLL path for Vim with absolute paths (i.e. specific to their own computer). 

This section will most-likely be removed in future versions.

### Plugins definitions

In this section of [`vimrc`](https://github.com/dr-costas/vim_pyde/blob/master/vimrc), are the plugins that will be used by Vim. If you have ever used Vim, then this section should be super familiar to you. If not, this is a typical section in every `vimrc` where the plugins that will be loaded by the plugin manager (in Vim PyDE is Plug) are defined. 

### General settings

In this section are loaded (i.e. sourced) the general settings for Vim PyDE. 

### Mappings and plugins settings

In this section are loaded the different mappings and plugins settings. 

## File `set_up_vim_pyde.py`

This file is the main script for installing Vim PyDE. It is written in Python (requires Python v. >= 3.0) and should be used only once, during the initial installation of Vim PyDE.

# Directories

## Directory `vim_settings`



## Directory `templates`

## Directory `plugins_settings`

## Directory `plugins_directories`

## Directory `other_files`
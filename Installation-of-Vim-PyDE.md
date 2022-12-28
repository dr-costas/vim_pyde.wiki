# Requirements

To install the Vim PyDE you will need the following:

* MacOS
* Homebrew installed
* Python v. 3.0 and above

Assuming that you already are on MacOS, to get Homebrew you need to follow the instructions on [Homebrew's installation page](https://brew.sh), which is running the command: 

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

# Installation

The installation of Vim PyDE will happen by running the installation script of Vim PyDE, [`set_up_vim_pyde.py`](https://github.com/dr-costas/vim_pyde/blob/master/set_up_vim_pyde.py). This script will install some packages from Homebrew and GitHub, and (if specified) also Vim from Homebrew. There is some logging functionality which will inform you for each process happening. 

Please refer below for how you can clone the code, what will be installed, and the installation process.

## Vim PyDE repository cloning

First of all, you will need to clone the repository of the Vim PyDE. To do this, you can follow the standard procedures from GitHub. In a nutshell, you can just run in your terminal

```bash
git clone git@github.com:dr-costas/vim_pyde.git ~/vim_pyde
```

Please note the `~/vim_pyde`, which will clone the Vim PyDE code into your home directory. This is not needed (i.e. you could clone it wherever you want) but it helps keep things tidy. **In this Wiki, there will be the assumption that you have installed Vim PyDE into your home directory**. If not, you would need to make the necessary adjustments, whenever needed. 

## What will/can be installed

The following can be installed with the Vim PyDE installation script, [`set_up_vim_pyde.py`](https://github.com/dr-costas/vim_pyde/blob/master/set_up_vim_pyde.py):

* NerdFonts from Homebrew, which are not already available into your system
* NodeJS from Homebrew
* Vim from Homebrew
* Plug from its [GitHub repo](https://github.com/junegunn/vim-plug)
* Vim plugins used by Vim PyDE (complete list will be in the Wiki)
* Universal CTags from Homebrew

You can control whether each of the above will be installed or not, by the flags offered by the [`set_up_vim_pyde.py`](https://github.com/dr-costas/vim_pyde/blob/master/set_up_vim_pyde.py) script. To see the full list of flags, you can run

```bash
python3 ~/vim_pyde/set_up_vim_pyde.py --help
```

Please note that if no component is specified for installation, then none will be installed. 

## Installation process

To install Vim PyDE and all of the above components, you need to run

```bash
python3 ~/vim_pyde/set_up_vim_pyde.py --install-everything
```

If you do not want to install everything (by using the `--install-everything` argument), then you can see the available arguments by running

```bash
python3 ~/vim_pyde/set_up_vim_pyde.py --help
```

The above will yield the following output at your terminal

       _    ___              ____        ____  ______
      | |  / (_)___ ___     / __ \__  __/ __ \/ ____/
      | | / / / __ `__ \   / /_/ / / / / / / / __/   
      | |/ / / / / / / /  / ____/ /_/ / /_/ / /___   
      |___/_/_/ /_/ /_/  /_/    \__, /_____/_____/   
                               /____/                
    
    
    usage: set_up_vim_pyde.py [-h] [--install-fonts] [--install-vim] [--install-plug] [--install-plugins] [--install-nodejs] [--install-universal-ctags] [--install-everything]
    
    options:
      -h, --help            show this help message and exit
      --install-fonts       Install available NerdFonts from Homebrew
      --install-vim         Install Vim from Homebrew
      --install-plug        Install Vim Plug
      --install-plugins     Install Vim plugins
      --install-nodejs      Install Node JS
      --install-universal-ctags
                            Install universal CTags
      --install-everything  Install everything, no-matter other choices
    
So, for example, if you want to install only NerdFonts, Vim, Plug, and plugins, you can do

```bash
python3 ~/vim_pyde/set_up_vim_pyde.py --install-fonts --install-vim --install-plug --install-plugins
```
# Technical guidelines [WIP]

In order to be considered for bundling with Vim, a colorscheme must…

## be fully functional in GUI Vim and TUI Vim
## be functional in environments that support 256 or fewer colors
## not depend on scarcely supported features
## handle degradation gracefully when a feature used by the colorscheme is not supported by the host environment
## handle every built-in highlight group
## must pass test suite XXXX

Additionally, a colorscheme should…

## avoid depending solely on typographic attributes to provide meaning
## avoid depending on external tool or setup
## avoid exposing options to the user
## avoid requiring any effort from the user
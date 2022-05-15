# Technical guidelines [WIP]

In order to be considered for bundling with Vim, a colorscheme must…

## Be fully functional in GUI Vim and TUI Vim

By "fully functional", we mean that, personal taste aside, the colorscheme shouldn't break any built-in feature or impair usability, both in GUI Vim *and* in TUI Vim.

If, say, `Folded` is legible in TUI Vim and not in GUI Vim, then the colorscheme should be considered broken.

## Be functional in environments that support 256 or fewer colors

Vim being a TUI program at its heart, we feel that every colorscheme distributed with it should support color terminals.

In an effort to preserve and fully support Vim's many usage patterns, we expect authors to provide explicit support for both 256c-ready and 16c-ready terminal emulators.

## Not depend on scarcely supported stylistic features

Simply put, there is no way for the author of a colorscheme to exert full control over how their work will look and feel in all situations. There are too many ways things can fail at one layer or another so it is best to not take anything as granted or count on some part of the whole system to be there to provide a sensible fallback.

For example, "true colors" is now relatively widely supported but a) it is not supported everywhere, and b) it is not supported in the same way everywhere it is supported. Therefore, only providing `gui*` colors and relying on `:help 'termguigolors'` is not exactly a good idea.

For another example, `:help highlight-ctermul` is poorly supported across the board so exclusively relying on it for something as important as `Statement` or some similar highlight group doesn't seem like a good idea either.

The features below are considered reliable:

- `#RRGGBB` values for `guifg`, `guibg`, and `guisp` in a GUI context,
- colors in the 16-255 range in a 256 colors context,
- `underline` and `reverse` in any context,

The features below are considered unreliable:

- colors in the 0-15 range in any non-GUI context,
- `bold` in any non-GUI context,

The features below are considered highly unreliable:

- `italic`, `strikethrough`, `undercurl` in any context,
- any value for `guisp` in a "true colors" context,

## Handle degradation gracefully when a feature used by the colorscheme is not supported by the host environment

If you decide to use one of the unreliable features listed in the previous section, make sure it doesn't affect the usability of the colorscheme when it is not available.

## Handle every built-in highlight group
## Must pass test suite XXXX

Additionally, a colorscheme should…

## Avoid depending solely on typographic attributes to provide meaning
## Avoid depending on external tool or setup
## Avoid exposing options to the user
## Avoid requiring any effort from the user
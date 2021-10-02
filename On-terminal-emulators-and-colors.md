# Generalities

## Color

## Typography

- Typographic attributes are defined with `term=` for `&t_Co == 0` and `cterm=` for `&t_Co >= 2`.
- `bold`, `reverse` and `underline` are widely supported `[c]term` values so they can be used relatively safely.
- `undercurl` and `strikethrough` are not widely supported `[c]term` values so they shouldn't be an important part of the colorscheme.
- `italic` is theoretically widely supported but Vim is currently incapable of detecting it properly in a cross-platform way.

# `&t_Co == 0`

- `cterm`, `ctermbg`, and `ctermfg` are ignored.
- Can only use typographic features (see above).

# `&t_Co == 2`

# `&t_Co == 8`

# `&t_Co == 16`

# `&t_Co == 88`

# `&t_Co == 256`
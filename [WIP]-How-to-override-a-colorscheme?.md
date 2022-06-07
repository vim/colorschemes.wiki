WIP WIP WIP WIP WIP

## TLDR

To override some of the colors of the existing colorscheme, for example `desert`, put the following into your `vimrc`:

```
augroup desert_override
    au!
    " I like green statements
    au Colorscheme desert hi Statement guifg=#5FD75F ctermfg=green
    " I like transparent background for terminals
    au Colorscheme desert hi Normal ctermbg=NONE
    " I like italic comments
    au Colorscheme desert hi Comment cterm=italic gui=italic
    " etc ...
augroup END

colorscheme desert
```


## Highlighting

Vim's screen is entirely made of text. Some of that text constitutes the chrome of the editor and the rest is dedicated to the syntax highlighting of the files edited in the editor.

In order to style all those items, Vim uses something called "highlight groups", kind of like tags applied to some specific pieces of text. The whole mechanism is made of two parts: the part responsible for applying specific highlight groups to specific pieces of text and the part responsible for determining how those highlight groups look. The latter is the part we are focusing on in this guide.

The job of a highlight group is to determine how a given item will look in a given environment. In the somewhat maximalist example below:

    highlight Visual guifg=#87afd7 guibg=#262626 gui=reverse ctermfg=110 ctermbg=235 cterm=reverse term=reverse

- `Visual` is the name of the highlight group,
- `guifg` is the foreground color in GUI Vim,
- `guibg` is the background color in GUI Vim,
- `gui` is the typographic attributes in GUI Vim,
- `ctermfg` is the foreground color in color terminals,
- `ctermbg` is the background color in color terminals,
- `cterm` is the typographic attributes in color terminals,
- `term` is the typographic attributes in monochrome terminals.

But highlight groups don't have to be so extensive. The following line would be just as valid, if less portable:

    highlight Visual gui=reverse

And, sometimes, all you want is for a given highlight group to look like another:

    highlight link Terminal Normal


## My editor, my style

Whether your favorite colorscheme came with Vim or not, you might find yourself in a situation where you would like to alter the style of some highlight groups… but without going through the trouble of editing the original colorscheme or creating your own. This is a two-steps process: identify the highlight groups you want to override, then override them.


### Identifying highlight groups

As mentioned above, highlight groups can be applied to Vim's chrome or to syntax items, but, as they are handled by two separate mechanisms, we can't inspect them the same way. We  will deal with syntax items first, and then with chrome items.


#### Syntax items

Vim provides a bunch of functions that can be used to identify highlight groups but they are a tad too low-level for everyday use. Here is a convenient higher-level wrapper:

    :command! Inspect echo map(synstack(line('.'), col('.')), 'synIDattr(v:val, "name")')

To use it…

1. execute it once,
2. position the cursor on the piece of text you want to inspect,
3. do `:Inspect<CR>`.

You should see a list of highlight groups being printed in the command-line:

    ['FooBar', 'BarBaz']

Those are the highlight groups of syntax items under your cursor: one of them is the one you are going to override. In some cases, you might get an empty list:

    []

which means that you should be targeting the `Normal` highlight group.


#### Chrome items

Chrome items can't be inspected interactively but they are all documented under `:help highlight-groups`. All you have to do is search for the one you want in that section.


#### Narrowing down

From there you should further inspect any highlight group you may have found earlier with:

    :hi FooBar

which might print a few different things:

    FooBar    xxx cleared                             " case 1: this highlight group has no style attribute and no link
    FooBar    xxx term=bold ctermfg=14 guifg=#ffdf00  " case 2: this highlight group is defined explicitly
    FooBar    xxx links to BazQuux                    " case 3: this highlight group is linked to another one

Syntax-level highlight groups are expected to be linked to a small number of generic highlight groups so it is rare to see the second case on first try, but the two first ones are pretty common. What to do next depends on the current case:

- Case 1, write down the name somewhere for the second step of the process.
- Case 2, write down the name somewhere for the second step of the process.
- Case 3, repeat the process with `BazQuux`, and again until you get to either case 1 or case 2.

At that point, you should have identified the desired highlight group.


### Overriding highlight groups

Now that we have identified the highlight group we want to override it is time to figure out how to apply that override at runtime.

Two principles first:

- the override has to be applied *after* the colorscheme is sourced,
- the override has to be applied *every time* the colorscheme is sourced.

Satisfying the first principle is easy enough, you put your own `highlight` commands after the `colorscheme` command in your `vimrc`:

    colorscheme something
    hi BazQuux ctermbg=yellow
    hi FrupZlad ctermbg=green

But what if you do `:colorscheme somethingelse` to try a new colorscheme, and go back with `:colorscheme something`? Well, your override is lost. To satisfy the second principle, you can use a neat feature: when Vim sources a colorscheme, it emits the `ColorScheme` event with the name of the new colorscheme as value. From there, it is easy to craft an autocommand that will apply the override every time the colorscheme is sourced:

    augroup my_style
        autocmd!
        autocmd ColorScheme something hi BazQuux ctermbg=yellow
                                  \ | hi FrupZlad ctermbg=green
    augroup END

Of course, this has to be put *before* any `colorscheme` line to take effect:

    augroup my_style
        autocmd!
        autocmd ColorScheme something hi BazQuux ctermbg=yellow
                                  \ | hi FrupZlad ctermbg=green
    augroup END
    colorscheme something

And you can even use a wildcard to have your style override *every* colorscheme:

    augroup my_style
        autocmd!
        autocmd ColorScheme * hi BazQuux ctermbg=yellow
                          \ | hi FrupZlad ctermbg=green
    augroup END
    colorscheme something


## Reference

For all things concerning autocommands, see the aptly named `:help autocommands`. For all things concerning syntax highlighting, see `:help syntax`.
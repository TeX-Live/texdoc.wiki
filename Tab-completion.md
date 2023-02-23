Version 4.0 and later Texdoc can provide a shell completion function via the `--print-completion` action. Please refer to the appropriate section of the Texdoc manual for more information on this feature. This page describes only outdated information.

***

If you want to use simple tab completion like:

```shell
$ texdoc bx[Tab]
bxbase  bxcjkjatype   bxdvidriver  bxenclose   bxjaprnind  bxnewfont   bxpapersize  bxtexlogo
bxcalc  bxdpx-beamer  bxeepic      bxjalipsum  bxjscls     bxorigcapt  bxpdfver
```

try to write the following line to your `.bashrc` or `.zshrc`:

* for bash

```sh
complete -W "$(awk '/^name[^.]*$/ {print $2}' $(kpsewhich -var-value TEXMFROOT)/tlpkg/texlive.tlpdb)" texdoc
```

* for zsh

A complete function written by a Texdoc author is available from [gist](https://gist.github.com/wtsnjp/07d2b4acb04d5286d12d10d6021c2716).

A simpler version is here:

```sh
compctl -k "(($(awk '/^name[^.]*$/ {print $2}' $(kpsewhich -var-value TEXMFROOT)/tlpkg/texlive.tlpdb)))" texdoc
```

Sources:

  - [first bash version](http://tug.org/pipermail/texdoc/2018q2/000449.html)
  - [first zsh version](http://tug.org/pipermail/texdoc/2018q2/000455.html)
  - [suggestion for improvement using awk](http://tug.org/pipermail/texdoc/2018q2/000463.html)

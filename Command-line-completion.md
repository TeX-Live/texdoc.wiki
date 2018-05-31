If you want to use simple shell completion like:

```shell
$ texdoc bx[Tab]
bxbase  bxcjkjatype   bxdvidriver  bxenclose   bxjaprnind  bxnewfont   bxpapersize  bxtexlogo
bxcalc  bxdpx-beamer  bxeepic      bxjalipsum  bxjscls     bxorigcapt  bxpdfver
```

try to write the following line to your `.bashrc` or `.zshrc`:

* for bash (thanks: [Norbert](http://tug.org/pipermail/texdoc/2018q2/000449.html))

```sh
complete -W "$(grep ^name $(kpsewhich -var-value TEXMFROOT)/tlpkg/texlive.tlpdb|grep -v '\.'|awk '{print$2}')" texdoc
```

* for zsh (thanks: [Paulo](http://tug.org/pipermail/texdoc/2018q2/000455.html))

```sh
compctl -k "(($(grep ^name $(kpsewhich -var-value TEXMFROOT)/tlpkg/texlive.tlpdb | grep -v '\.' | awk '{print $2}' | tr '\n' ' ')))" texdoc
```

## fz.sh for better completion

[fz](https://github.com/changyuheng/fz) is a bash/zsh plugin that seamlessly adds fuzzy search to tab completion of z.sh. `z.lua` can work with it for better completion result, just define a `_z` function and pass all the arguments to `_zlua`:

```bash
function _z() { _zlua "$@"; }
```

After that, you can source `fz.sh` in your shell rc. If you are using zsh with antigen, you may init them together:

```bash
antigen boundle skywind3000/z.lua
antigen boundle changyuheng/fz
function _z() { _zlua "$@"; }
```
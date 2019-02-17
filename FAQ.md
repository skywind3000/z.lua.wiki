## fz.sh for better completion

[fz](https://github.com/changyuheng/fz) is a bash/zsh plugin that seamlessly adds fuzzy search to tab completion of z.sh. `z.lua` can work with it for better completion result, just define a `_z` function and pass all the arguments to `_zlua`:

```bash
_z() { _zlua "$@"; }
```

After that, you can source `fz.sh` in your shell rc.
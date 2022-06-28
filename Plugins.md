A plugin can be installed by dropping it in as a sub-directory of `$LUAENV_ROOT/plugins`, or it can be located elsewhere on the system as long as `luaenv-*` executables are placed in the `$PATH` and hooks are installed accordingly somewhere in `$LUAENV_HOOK_PATH`.

## Approved plugins

These plugins are endorsed by luaenv maintainers.

- [build][lua-build] - Compile and **install Lua**

## Community plugins

In alphabetical order:

 - [luarocks][luaenv-luarocks] - **Install luarocks** for luaenv
 - [update][luaenv-update] - **Update luaenv** and installed plugins

[lua-build]: https://github.com/cehoffman/lua-build
[luaenv-luarocks]: https://github.com/Sharparam/luaenv-luarocks
[luaenv-update]: https://github.com/Sharparam/luaenv-update
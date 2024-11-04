# `physfs.nvim`

<!--toc:start-->

- [Usage](#usage)
  - [Building PhysicsFS](#building-physicsfs)
- [Install](#install)
- [Reference](#reference)

<!--toc:end-->

`physfs.nvim` is a Neovim plugin with bindings to Lua for [`PhysicsFS`](https://github.com/icculus/physfs), a library which provides abstract access to various archive formats.

## Usage

To install `physfs.nvim`, first ensure [LuaRocks](https://luarocks.org/) and [PhysicsFS](https://github.com/icculus/physfs) are installed. PhysicsFS can be acquired from your system's package manager, [homebrew](https://formulae.brew.sh/formula/physfs), or by building it yourself.

### Building PhysicsFS

See the `physfs` [installation document](https://github.com/icculus/physfs/blob/main/docs/INSTALL.txt) for details. An overview of the instructions are provided below:

```sh
git clone git@github.com:icculus/physfs.git
cd physfs && mkdir build && cd build
cmake ..
sudo make install
```

## Install

Install `physfs.nvim` with `luarocks`:

```sh
luarocks install physfs.nvim
```

Or, build the rock from a clone of the repository:

```sh
git clone git@github.com:pearagit/physfs.nvim.git
cd physfs.nvim
luarocks build
```

## Reference

See [`lua/physfs-nvim/types.lua`](./lua/physfs-nvim/types.lua) for the Lua C API, and the [PhysicsFS API Reference](https://icculus.org/physfs/docs/html/) for usage.

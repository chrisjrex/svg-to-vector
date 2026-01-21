# svg-to-vector

A command-line tool to convert SVG files into Android VectorDrawable XML format.

## Installation

### Using dotfiles (Recommended)

If you're using the [dotfiles configuration](https://github.com/chrisjrex/dotfiles), this tool is automatically installed to `~/.local/tools/svg-to-vector` during setup.

### Manual Installation

```bash
git clone https://github.com/chrisjrex/svg-to-vector.git ~/.local/tools/svg-to-vector
```

Add to your PATH in `~/.zprofile` or `~/.zshrc`:

```bash
export PATH="$PATH:$HOME/.local/tools/svg-to-vector/bin"
```

## Usage

Convert an SVG file to Android VectorDrawable XML:

```bash
vd-tool -c -in input.svg -out output.xml
```

### Common Options

- `-c` - Convert mode
- `-in <file>` - Input SVG file
- `-out <file>` - Output XML file

## Requirements

- Java Runtime Environment (JRE)

## License

This tool is based on the Android VectorDrawable converter from the Android Asset Studio.

# dotfiles

My Unix configuration files, managed with GNU Stow.

## Installing

Install Git, Make, and GNU Stow, then clone the repository into `~/dotfiles`:

```bash
git clone https://github.com/lucasgs/dotfiles.git ~/dotfiles
cd ~/dotfiles
```

Run the installer for your platform:

```bash
make mac     # macOS (also the default when running make)
make linux   # Linux
```

Both targets link the shared packages, including `bin` and `md2pdf`, into your home directory. macOS also installs `aerospace`; Linux also installs `x` and `i3`. Applications and their dependencies must be installed separately.

To link or refresh an individual package:

```bash
make stow-nvim
make stow-md2pdf
```

To remove links:

```bash
make unstow-nvim  # One package
make clean        # All packages listed in the Makefile
```

You can also use Stow directly from the repository, including for packages not listed in the Makefile:

```bash
stow --target "$HOME" nvim tmux
```

If Stow reports a conflict with an existing file, move or back up that file before retrying.

## Markdown to PDF

The `bin` package provides `~/.local/bin/md2pdf`, and the `md2pdf` package provides `~/.config/md2pdf/style.css`. Link both with:

```bash
make stow-bin stow-md2pdf
```

Install Pandoc and WeasyPrint, and ensure `~/.local/bin` is on your `PATH`. Convert a file or folder with:

```bash
md2pdf document.md
md2pdf ./documents
md2pdf ./documents --recursive
```

PDFs are written alongside their Markdown files with the same base name. Existing PDFs at those paths are overwritten.

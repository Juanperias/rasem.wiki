# Using the arch script
If you use arch linux you can install rasem running this script.

```bash
./install-arch.sh
```
With this you can create your project using
```bash
rasem new <project-name>
```
# Manual installation
For install rasem you need this programs
	1. clang
	2. [i386-elf-ld](https://github.com/mell-o-tron/MellOs/blob/main/A_Setup/setup-gcc-debian.sh)
	3. nasm
	4. rust
	5. qemu

una vez descargado todo debes de clonar el repositorio y usar
```bash
git clone https://github.com/juanperias/rasem
cd rasem
cargo install rasem --path .
```
after following the steps you should have rasem installed.

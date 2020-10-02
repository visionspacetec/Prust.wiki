## How To Run This Project
Please refer to "prust-embedded/README.md" if you want a more detailed and more device independent explanation.
### Dependencies
Rust Nightly is required, also these are the commands you should enter to install other dependencies.
To install rust nightly assuming you have rustup;
```
rustup override set nightly
```
For cargo and rust dependencies you can type;
```
sudo apt install pkg-config libusb-1.0-0-dev libudev-dev libftdi1-dev
cargo install cargo-flash
cargo install cargo-binutils
rustup component add llvm-tools-preview
rustup target add thumbv7em-none-eabihf
```
For installing gdb-multiarch you can type;
```
sudo apt install gdb-multiarch
```
(New) Important: If you have openocd from apt you should uninstall it, instead install openocd binaries with xmp.
Instructions are [here](https://xpack.github.io/openocd/install/) to install it with xpm. After that you can add the installed openocd binary to the PATH variable.
### Compiling
```
cargo build
```
### To deploy to the board
To deploy the program to the board opening in debug mode is enough.
To run the debugger server first run openocd server;
```
openocd
```
On another terminal type
```
cargo run
```
Now the debugger is connected. If we want to monitor the execution of the program debugger is useful but can close these programs since the program is loaded to the board, so we can close both terminals after ensuring
the programs ran expectedly at the start. After pressing the Reset button on the board (black button), all is done!   

To send a query go to the /client directory. To send and receive packets you can use the client crate.
Check "How to Use The Client Crate" for more information.

## Testing PUS crate
For unit testing the spp crate enter;
```
cd pus
cargo utest

```
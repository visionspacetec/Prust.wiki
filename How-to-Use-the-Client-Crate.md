To see the usage of the client crate after entering the Prust/client run `cargo run help`. The usage currently being used is shown below;
```
USAGE:
    client [OPTIONS] [SUBCOMMAND]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -n <exit_after_n>        Number of packets to recieve before termination [default: 2]

SUBCOMMANDS:
    exec_func     Sends a request to execute a function defined
    help          Prints this message or the help of the given subcommand(s)
    new_report    Creates new housekeeping report structure
    one_shot      Sends a one shot request for the specified hk id
```
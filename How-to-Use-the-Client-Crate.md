## Usage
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
## Example Usages
To send a TC[8,1] function execute packet, enter the command for example. 
```
cargo run exec_func -f=set_led -a=0,0
```
Here the argument is indicated by "-a" and is a u8 byte array, the function name is indicated by "-f".
In this example, you will get a response like this;
```
The packet send:
[24, 42, 192, 0, 0, 25, 32, 8, 1, 0, 0, 115, 101, 116, 95, 108, 101, 100, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0]
TM SUCCESS RESPONSE
TM pack:
SpacePacket {
    primary_header: PrimaryHeader {
        ver_no: 0,
        type_flag: false,
        sec_header_flag: true,
        apid: 42,
        seq_flags: (
            true,
            true,
        ),
        packet_name: 0,
        data_len: 14,
    },
    data: TmPacket {
        header: TmPacketHeader {
            pus_ver_no: 2,
            time_ref_status: 0,
            service_type: 1,
            message_subtype: 7,
            message_type_counter: 0,
            destination_id: 42,
            abs_time: 0,
        },
        user_data: TxUserData {
            packet_error_control: 0,
            data: ServiceSuccess {
                request_id: RequestId {
                    ver_no: 0,
                    packet_type: true,
                    sec_header_flag: true,
                    apid: 42,
                    seq_flags: (
                        true,
                        true,
                    ),
                    packet_seq_count: 0,
                },
            },
        },
    },
}
The packet recieved (in bytes):
[8, 42, 192, 0, 0, 14, 32, 1, 7, 0, 0, 0, 42, 0, 0, 24, 42, 192, 0, 0, 0]
```
Since n is 2 by default and only one response comes program will need to be terminated by an interrupt.
The usage of this subcommand can be learned by `cargo run exec_func --help. For example, usage of this subcommand is like this;
```
client-exec_func 
Sends a request to execute a function defined

USAGE:
    client exec_func [OPTIONS]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -a <args>             arguments of the function
    -f <func_name>        func_id of the function

```
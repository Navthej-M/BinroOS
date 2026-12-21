# BinroOS

NOTE: Yet this project is at it's very basic -- simply, just boots up, able to show initilizing logs. Next, I wanna work with the Memory Manager

Named it after nothing.
Just Binary Root sounds cool, so, I merged 'em and named this Binro (BINary ROot)

The main goal is to port Newlib, GNU TOOLS.
Currently, only <10% is even made. This will take a while to complete.

The MakeFile, by default, supports to emulate the OS using either QEMU or BOCHS.

``` bash
make emulate-qemu   # emulate using qemu
make emulate-bochs  # emulate using bochs
```

This project depends on the following tools to do specific task:
- Limine (`licenses/LIMINE.TXT`)

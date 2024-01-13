Welcome to the pdp11_rl_ekermit wiki!

Usage example via SIMH:

'''
$ kermit
C-Kermit 9.0.301 OPEN SOURCE:, 19 Jul 2011, for Linux (64-bit)
 Copyright (C) 1985, 2011,
  Trustees of Columbia University in the City of New York.
Type ? or HELP for help.
(/tmp/) C-Kermit>ssh 127.0.0.1
Connecting via command "ssh -e none 127.0.0.1"
 Escape character: Ctrl-\ (ASCII 28, FS): enabled
Type the escape character followed by C to get back,
or followed by ? to see other options.
----------------------------------------------------
todd@127.0.0.1's password: 
Welcome to Ubuntu 22.04.2 LTS (GNU/Linux 6.2.0-39-generic x86_64)
Last login: Sat Jan 13 15:15:52 2024 from 127.0.0.1
$ dd if=rawRL02.dsk bs=512 count=20460|sha256sum
20460+0 records in
20460+0 records out
10475520 bytes (10 MB, 10 MiB) copied, 0.0498505 s, 210 MB/s
1c0f586b6984671b23a9d9226f8c1b11812e4e906d13f0193afd2467bddc39da  -
$pdp11
PDP-11 simulator V4.0-0 Current        git commit id: 4dfb3508
Disabling XQ
./pdp11.ini-1> set cpu 11/70
%SIM-INFO: RQ: RQDX3 controller not valid on a Unibus system, changing to UDA50
%SIM-INFO: RQB: RQDX3 controller not valid on a Unibus system, changing to UDA50
%SIM-INFO: RQC: RQDX3 controller not valid on a Unibus system, changing to UDA50
%SIM-INFO: RQD: RQDX3 controller not valid on a Unibus system, changing to UDA50
sim> set cpu 32k
sim> set rl0 enable
sim> set rl0 rl02
sim> att rl0 rawRL02.dsk
sim> set console pchar=37777777777
sim> load ek.ptap
sim> go 0
. S~H @-#&3~,?:
----------------------------------------------------
SF
X to cancel file,  CR to resend current packet
Z to cancel group, A for status report
E to send Error packet, Ctrl-C to quit immediately: A
rldisk01.b64 => rldisk01.b64
Size: 13981016, Type: binary
    File   Percent       Packet
    Bytes  Done     CPS  Length
 13981016  100%   10196       7  [OK]
ZB
----------------------------------------------------


(/tmp/) C-Kermit>quit
 A network connection to ssh -e none 127.0.0.1 might still be active.

OK to exit? y
Closing ssh -e none 127.0.0.1...OK
$ base64 -d rldisk01.b64 > rldisk01.img
$ dd if=rldisk01.img bs=512 count=20460|sha256sum
20460+0 records in
20460+0 records out
10475520 bytes (10 MB, 10 MiB) copied, 0.0445654 s, 235 MB/s
1c0f586b6984671b23a9d9226f8c1b11812e4e906d13f0193afd2467bddc39da  -
'''
Comments:
The SIMH pdp11 software needs to be v4.0 or newer. (v3.8 has a bug with the clock.)

The sha256sum was used through dd to limit the data to the size of a RL02 disk. (SIMH adds to the end.)

The ek program will copy RL0 ( drive zero ). 





In order to find which firmware version you are running, you can telnet to your device on port 2000, and the version string should immediately be displayed to you.

# Generation 2

- EMWERK-JB201_V2-1.0.69, Gecko_OS-STANDARD-4.2.7-11064, WGM160P
  - available only on JuiceBox Generation 2, but we don't know what other eligibility criteria there might be
  - https://github.com/JuiceRescue/juicepassproxy/issues/93
  - default configuration have a web console and telnet disabled, enabling telnet works but reverted automaticaly back to disabled

- EMWERK-JB201-1.0.46, Gecko_OS-STANDARD-4.2.7-11064, WGM160P
  - available only on JuiceBox Generation 2
  - seems to be the most widely deployed firmware for JuiceBox Generation 2
  - communicates using UDP protocol version v09u (unencrypted) or v09e (encrypted).
  - accepts setting offline and online current
  - reverts to offline current after around 5 minutes of no server communication
  - The first device that was controlled locally by JPP https://github.com/JuiceRescue/juicepassproxy/pull/69
  - Known Issues
    - When charging Volvo XC40 the voltage drops from aroung 220 V to 139-140 V. This happen to more than one device, and does not happen when charging Bolt or BYD Yuan Plus             

# Generation 1

- EMWERK-JB_1_1-1.4.0.28, 2021-04-27T20:39:50Z, ZentriOS-WZ-3.6.4.0
  - available only on JuiceBox Generation 1
  - communicates using UDP protocol version v07 and in EU also v08 and (apparently) then encrypted
  - v7 supports persistent offline and run-time online current, uses/reports operating at the offline current (as runtime current) upon first contact with server, but does not explicitly send its offline current rating in every message like protocol v09x (above) does

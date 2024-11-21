# Commands that are helpfull on the telnet console (port 2000)


## help OR ? - On Gen 1 units shows Help options for the ZentriOS Command API ...
```
  help all        -> Print a list of all Commands and Variables
  help commands   -> Print a list of Commands
  help variables  -> Print a list of readable Variables
  help <command>  -> Print help for a specific Command
  help <variable> -> Print help for a specific Variable

  Additional help is available online at http://docs.zentri.com
```
## get all - List most of device parameters, including network configuration
- https://docs.silabs.com/gecko-os/2/amw007-w00001/latest/cmd/commands

## list - Show which server Juicebox will use to comunicate
- the host and port indicated on UDPC line
- Apparently this command shows the active UDP connection 
- https://docs.silabs.com/gecko-os/2/amw007-w00001/latest/cmd/commands#stream-list
```
> list
! # Type  Info
# 1 FILE  godaddy_ca.pem-1.0.0 (1390, 0)
# 2 UDPC  juicenet-udp-prod3-usa.enelx.com:8047 (6536)
```
or 
```
> list
! # Type  Info
`# 0 FILE  webapp/index.html-1.4.0.24 (1995, 0)`
`# 1 UDPC  jbv1.emotorwerks.com:8042 (10506)`
```

## network_lookup - Test DNS resolution
- https://github.com/JuiceRescue/juicepassproxy/issues/91#issuecomment-2420092731
- https://docs.silabs.com/gecko-os/2/amw007-w00001/latest/cmd/commands#network-lookup
```
> network_lookup jvb1.emotorwerks.com
network_lookup jvb1.emotorwerks.com
192.168.0.18

> nlo directory-api.emotorwerks.com
nlo directory-api.emotorwerks.com
192.168.0.18

> nlo juicenet-udp-prod3-usa.enelx.com
nlo juicenet-udp-prod3-usa.enelx.com
192.168.0.18
```

## set UDPC per Telnet
```
$ telnet <IP Juicebox> 2000
```
then:
```
> set ud c h <IP of your juicepassproxy>
> save

> set ud c p <Port>
> save

> reboot
```
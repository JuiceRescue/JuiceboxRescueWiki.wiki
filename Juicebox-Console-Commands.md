# Commands that are helpfull on the telnet console (port 2000)


## help

## get all - List most of device parameters, including network configuration

## list - Show which server Juicebox will use to comunicate
- the host and port indicated on UDPC line
```
> list
! # Type  Info
# 1 FILE  godaddy_ca.pem-1.0.0 (1390, 0)
# 2 UDPC  juicenet-udp-prod3-usa.enelx.com:8047 (6536)
```

## network_lookup - Test DNS resolution
- https://github.com/JuiceRescue/juicepassproxy/issues/91#issuecomment-2420092731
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
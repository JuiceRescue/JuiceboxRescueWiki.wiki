# How it worked using only ENEL X servers:
```mermaid
graph TD;
    JuiceBox-->ENEL_X;
```

# How it can work with juicepassproxy only getting data and keep using ENEL X servers 
```mermaid
graph TD;
    JuiceBox-->juicepassproxy;
    juicepassproxy-->MQTT;
    juicepassproxy-->ENEL_X;
    MQTT-->homeassistant;
```

# How it can work with local control or monitoring using juicepassproxy 
```mermaid
graph TD;
    JuiceBox-->juicepassproxy;
    juicepassproxy-->MQTT;
    MQTT-->homeassistant;
```

# How the protocol apparently works
   - at the boot process juicebox try to connect to a directory server to get information about what server should be used
      - if juicebox received a response it tries to use the defined server
      - if not able to get response it uses a standard server
   - The comunication uses UDP packets
      - the device send messages to server and server give responses
      - the messages have the SERIAL NUMBER and some have also a version of protocol that is being used 
         - https://github.com/JuiceRescue/juicepassproxy/blob/3bbe18849137dd60a47a0fb7cf7c9da6080d9aea/test_message.py
   - Devices should accept two parameters
      - Max Charging Current (Online)
         - The current that can be used when the charger is connect to server
      - Max Charging Current (Offline)
         - The current that can be used when the charger does not have communication to the server
         - Safer value for single device normally is the circuit current
         - Safer value for circuit sharing device is a lower value that can be used by all devices that share the circuit

- UDP port we find that was used by devices (any port can be used as it is just UDP, but here is a reference for port redirects and packet captures analysis) :
   - 8042
   - 8043
   - 8047
   - 9004 (found on one device in Brazil 2024-11, ENEL X are probably changing ports)

# How you can make your juicebox talk to juicepassproxy
- Masquerade all UDP traffic from juicebox sending it to juicepassproxy instead of ENEL X servers
- Make DNS changes on your network forcing your device use juicepassproxy as ENEL X server
    - You chave to check which addresses you juicebox is using, normally **jbv1.emotorwerks.com**
- Change your juicebox to point to your juicepassproxy server
    - this can be made manually or juicepassproxy can do this using telnet and command **udpc**

JPP was made to be used together with Home Assistant, this make easier to control from Home Assistant.

But there are some cases where people just want to get data from MQTT, here some references for that

Here are some examples, the topic names can change depending of JPP configuration


- values that came from JPP / one topic for each value
    - hmd/sensor/JuiceBox/**Current**/state  
    - hmd/sensor/JuiceBox/**Voltage**/state
    - hmd/sensor/JuiceBox/**Energy--Lifetime-**/state

- send values to JPP for controlling Juicebox
    - hmd/number/JuiceBox/**Max-Current-Online-Wanted-**/command
    - hmd/number/JuiceBox/**Max-Current-Offline-Wanted-**/command


You can see some discussion about this usage on : 
https://github.com/JuiceRescue/juicepassproxy/pull/69#issuecomment-2599925505


 
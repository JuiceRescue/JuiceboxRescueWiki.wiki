
- Your juicepassproxy is using port 8042 and your juicebox device are sending packets to port 8047 (or vice-versa)
   - you have to adjust the port to match the port used by juicebox
   - when using docker you can add an extra port mapping definition on the docker-compose file
```
ports:
   8042:8042/udp
   8047:8042/udp
``` 

- Your juicepassproxy is not receiving messages because you have not specified the correct IP Address
   - juicepassproxy will try to identify the ip address used, but when running on docker ontainer it can identifify the container IP and not the real host IP
   - in this case you can configure the  correct address using **JPP_HOST** enviroment variable, or change the container network mode to **host** 


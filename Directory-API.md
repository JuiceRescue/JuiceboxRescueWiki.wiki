On startup, the JuiceBox will make a request to `https://directory-api.emotorwerks.com/v1/profiles/juicebox/<serial>/`

This server returns a JSON response like:
```json
{
  "api_base": "https://api-prod-local-us.enelx.com/services/v1/upt-device/",
  "control_api_endpoint": "https://jbv1-api.emotorwerks.com",
  "device_https_endpoint": "https://juicenet-prod3-usa.enelx.com",
  "device_ocpp_endpoint": "wss://ocpp-prod2-usa.enelx.com:443/ocpp16j",
  "device_protocol": "JuiceNet",
  "device_udp_endpoint": "juicenet-udp-prod3-usa.enelx.com:8047",
  "encrypt": false,
  "jb_udp": "juicenet-udp-prod3-usa.enelx.com:8047",
  "jnpv": 9,
  "payment_ui_host": "https://smart-usa.enelxway.it/",
  "smart_router_host": "https://smart-usa.enelxway.it/",
  "smart_ui_host": "https://smart-usa.enelxway.it/"
}
```

Another sample response received on 2024-11 for a device in Brazil
```json
{
  "control_api_endpoint" : "https://juicenet-prod4.enelx.com",
  "device_https_endpoint" : "https://juicenet-prod4.enelx.com",
  "device_ocpp_endpoint" : "https://juicenet-prod4.enelx.com",
  "device_protocol" : "Both",
  "device_udp_endpoint" : "juicenet-udp-prod4-exw.enelx.com:9004",
  "encrypt" : "false"
}
```


On the Gecko versions, TLS can be disabled and this directory server can be spoofed.

# soundbox-pay

Prototype pay page for the Payment Soundbox v1 bench demo. **Test only: no real money moves.**

A customer scans the shop's QR card, which opens this page with ?d=<device id>&n=<shop name>&r=<raast id>.
The page publishes the payment over MQTT (wss) to the shop's soundbox, and the soundbox announces the
amount aloud in Urdu.

- index.html: the page (MQTT.js over WebSockets)
- config.json: broker address, updated whenever the demo tunnel restarts

The broker login in config.json can only send payments and read speaker status; it can't control devices.

Source of truth: the private soundbox-project repo (1/web/).

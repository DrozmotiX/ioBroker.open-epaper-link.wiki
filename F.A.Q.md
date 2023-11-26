**Frequently Asked Questions**

## Do I really need a extra Access Point?

Yes, you definitely need the Access Point. The adapter solely establishes the connection to the OEPL Access Point, and communication between the display and iobroker always occurs through this Access Point. It's crucial for transmitting information between the iobroker system and the display via the OEPL Access Point.

## Why not using mqtt instead of websocket?

WebSocket and MQTT are both protocols used for communication but serve different purposes.

WebSocket provides a bidirectional, full-duplex communication channel over a single, long-lived connection. It's designed for real-time, interactive web applications where data exchange happens instantly between a client and a server. WebSocket is well-suited for applications requiring continuous, low-latency data updates, such as live chats or real-time notifications.

On the other hand, MQTT (Message Queuing Telemetry Transport) is a lightweight, publish-subscribe messaging protocol ideal for IoT (Internet of Things) and sensor networks. MQTT follows a pub/sub model, where devices publish messages to specific topics, and subscribers receive messages from topics they're interested in. It's efficient in low-bandwidth, high-latency, or unreliable networks and is commonly used in scenarios like remote monitoring, telemetry, or connecting various IoT devices.

In summary, WebSocket focuses on real-time bidirectional communication for web applications, while MQTT is optimized for efficient messaging and data exchange among IoT devices in resource-constrained environments.
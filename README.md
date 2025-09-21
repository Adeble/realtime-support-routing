# realtime-support-routing
Built a Go/Kafka real-time support router. Event-driven consumer scores tickets by priority, language, and tier, then publishes a RouteAssigned event to per-queue topics. Dockerised for one-command startup. Designed for resilience, low latency, and clear observability. 

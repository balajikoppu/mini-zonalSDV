# mini-zonalSDV
## Data Flow and Communication Design

---

# Introduction

The purpose of this document is to define how services exchange
information within the Mini Zonal SDV Platform.

The platform follows a publish-subscribe communication model using MQTT.

Every service owns its data and publishes information through clearly
defined topics.

Consumers subscribe only to the information they require.

This approach reduces coupling between services and allows the platform
to scale without introducing direct service dependencies.

---

# Communication Principles

Several rules apply throughout the platform.

### Rule 1

A service owns the data it publishes.

Other services may consume that data but may not modify it.

---

### Rule 2

Services communicate through MQTT topics only.

Direct service-to-service calls are not permitted.

---

### Rule 3

Topic names must be predictable and human readable.

---

### Rule 4

Every message must contain metadata.

At minimum:

- timestamp
- source
- message_type

---

### Rule 5

Messages should represent events rather than commands whenever possible.

Event-driven systems are easier to scale and maintain.

---

# MQTT Topic Structure

The platform follows a hierarchical topic naming convention.

General format:

vehicle/<zone>/<service>/<message_type>

Examples:

vehicle/front/camera/status

vehicle/front/radar/detection

vehicle/rear/brake/status

vehicle/cabin/hmi/status

vehicle/central/ota/update_request

vehicle/central/health/status

This structure makes topics easy to discover and filter.

---

# Topic Ownership

Every topic has a single owner.

Ownership means responsibility for publishing the data.

---

## Camera Service

Published Topics

vehicle/front/camera/status

vehicle/front/camera/frame_event

vehicle/front/camera/heartbeat

Subscribed Topics

None during initial implementation.

---

## Radar Service

Published Topics

vehicle/front/radar/status

vehicle/front/radar/detection

vehicle/front/radar/heartbeat

Subscribed Topics

None during initial implementation.

---

## Sensor Manager

Published Topics

vehicle/front/sensor_manager/status

vehicle/front/sensor_manager/health

Subscribed Topics

vehicle/front/camera/status

vehicle/front/radar/status

vehicle/front/camera/heartbeat

vehicle/front/radar/heartbeat

---

## Brake Service

Published Topics

vehicle/rear/brake/status

vehicle/rear/brake/heartbeat

Subscribed Topics

vehicle/rear/brake/command

vehicle/central/ota/update_request

---

## Lighting Service

Published Topics

vehicle/rear/lighting/status

vehicle/rear/lighting/heartbeat

Subscribed Topics

vehicle/rear/lighting/command

vehicle/central/ota/update_request

---

## Actuator Manager

Published Topics

vehicle/rear/actuator_manager/status

Subscribed Topics

vehicle/rear/brake/status

vehicle/rear/lighting/status

---

## HMI Service

Published Topics

vehicle/cabin/hmi/status

vehicle/cabin/hmi/heartbeat

Subscribed Topics

vehicle/central/vehicle_state/update

vehicle/central/health/status

---

## Notification Service

Published Topics

vehicle/cabin/notification/status

Subscribed Topics

vehicle/central/ota/status

vehicle/central/health/status

---

## Display Manager

Published Topics

vehicle/cabin/display/status

Subscribed Topics

vehicle/cabin/hmi/status

vehicle/cabin/notification/status

---

## Vehicle State Manager

Published Topics

vehicle/central/vehicle_state/update

vehicle/central/vehicle_state/heartbeat

Subscribed Topics

vehicle/front/sensor_manager/status

vehicle/rear/actuator_manager/status

vehicle/cabin/hmi/status

---

## OTA Manager

Published Topics

vehicle/central/ota/update_request

vehicle/central/ota/status

Subscribed Topics

vehicle/+/+/ota_ack

The OTA Manager collects update acknowledgements from services.

---

## Logging Service

Published Topics

vehicle/central/logging/status

Subscribed Topics

vehicle/+/+/status

vehicle/+/+/heartbeat

vehicle/central/ota/status

The Logging Service acts primarily as a consumer.

---

## Health Monitor

Published Topics

vehicle/central/health/status

Subscribed Topics

vehicle/+/+/heartbeat

The Health Monitor is responsible for service availability tracking.

---

# Standard Message Format

All messages must follow a common structure.

Example:

{
  "timestamp": "2026-06-03T10:15:30Z",
  "source": "camera_service",
  "message_type": "status",
  "payload": {}
}

Using a common structure simplifies logging, monitoring and debugging.

---

# Heartbeat Message

Purpose:

Indicate that a service is alive.

Example:

{
  "timestamp": "2026-06-03T10:15:30Z",
  "source": "camera_service",
  "message_type": "heartbeat",
  "payload": {
    "status": "alive"
  }
}

Expected interval:

5 seconds

---

# OTA Message Flow

The OTA process follows a simple orchestration model.

Step 1

OTA Manager publishes update request.

Topic:

vehicle/central/ota/update_request

---

Step 2

Service receives request.

---

Step 3

Service publishes acknowledgement.

Topic:

vehicle/<zone>/<service>/ota_ack

---

Step 4

OTA Manager records progress.

---

Step 5

OTA Manager publishes completion status.

Topic:

vehicle/central/ota/status

---

# Health Monitoring Flow

Step 1

Every service publishes heartbeat.

---

Step 2

Health Monitor receives heartbeat.

---

Step 3

Health registry is updated.

---

Step 4

If heartbeat timeout occurs, service is marked unhealthy.

---

Step 5

Health status event is published.

Topic:

vehicle/central/health/status

---

# Vehicle State Flow

Step 1

Zone services publish local status.

---

Step 2

Zone managers aggregate local information.

---

Step 3

Vehicle State Manager receives aggregated updates.

---

Step 4

Vehicle state is refreshed.

---

Step 5

Updated vehicle state is published.

Topic:

vehicle/central/vehicle_state/update

---

# Logging Flow

Step 1

Services publish operational events.

---

Step 2

Logging Service subscribes to events.

---

Step 3

Events are normalized.

---

Step 4

Events are written to persistent storage.

---

# Design Considerations

The communication model intentionally favors simplicity.

The goal is to make service interactions visible and easy to debug
while still demonstrating concepts commonly found in modern SDV
platforms.

Future versions may introduce:

- DDS
- SOME/IP
- Event schemas
- Message versioning
- Service discovery
- Security controls
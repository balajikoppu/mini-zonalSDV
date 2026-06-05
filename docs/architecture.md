# mini-zonalSDV
## Architecture Document

---

# Introduction

This project is a simplified Software Defined Vehicle (SDV) platform
designed to demonstrate how modern vehicle software can be organized
around zonal controllers and centralized compute services.

The goal is not to replicate the complete complexity of a production
vehicle. Instead, the objective is to build a platform that captures
the architectural principles currently shaping next-generation vehicle
programs.

The system is designed as a collection of independent services running
inside Docker containers and communicating through a common messaging
backbone.

Every major responsibility in the vehicle is represented as a service
with a clearly defined ownership boundary.

---

# Why a Zonal Architecture?

Traditional vehicle architectures typically consist of many individual
ECUs connected through one or more CAN networks.

As vehicles continue to add software features, this approach becomes
more difficult to scale. Wiring complexity increases, software updates
become harder to manage, and data must travel through multiple layers
before reaching the services that need it.

Modern SDV programs are moving toward zonal architectures.

In a zonal architecture, software and hardware responsibilities are
grouped according to physical regions of the vehicle. Each zone is
managed by a controller responsible for collecting local information
and interacting with centralized compute services.

This project adopts that model because it better reflects the direction
of modern automotive software development.

---

# System Overview

The platform consists of two major layers.

1. Central Compute
2. Zonal Services

The Central Compute layer owns vehicle-wide responsibilities.

The Zonal layer owns region-specific responsibilities.

Communication between both layers takes place through MQTT.

---

# Central Compute

The Central Compute layer acts as the brain of the vehicle.

Rather than implementing vehicle functionality directly, it coordinates,
monitors and manages the services running throughout the platform.

The following services belong to Central Compute.

---

## Vehicle State Manager

The Vehicle State Manager maintains a consolidated view of the vehicle.

Examples of managed information include:

- Service availability
- Sensor status
- Brake status
- Vehicle operating mode
- OTA version information

The purpose of this service is to provide a single source of truth
for vehicle state information.

---

## OTA Manager

The OTA Manager is responsible for software update orchestration.

Its responsibilities include:

- Tracking software versions
- Initiating update requests
- Monitoring update progress
- Receiving update acknowledgements

The OTA Manager does not perform installations directly.

Instead, it coordinates update activities performed by individual
services.

---

## Logging Service

The Logging Service collects operational information from every service
running in the platform.

Centralized logging makes troubleshooting significantly easier because
engineers can review system activity from a single location.

Examples include:

- Service startup events
- Communication events
- Errors
- Warnings
- OTA activity

---

## Health Monitor

The Health Monitor continuously evaluates system health.

Every service is expected to publish periodic heartbeat messages.

If a service stops responding within a defined interval, the Health
Monitor records the event and marks the service as unhealthy.

This mechanism forms the foundation of fault detection.

---

# Front Zone

The Front Zone represents vehicle systems located toward the front of
the vehicle.

In a real vehicle this could include:

- Cameras
- Radar sensors
- Ultrasonic sensors

For the current project the Front Zone contains the following services.

---

## Camera Service

Simulates camera-generated information.

Initially the service will publish simulated sensor data.

Future versions may include actual computer vision pipelines.

---

## Radar Service

Simulates radar-generated detections.

The service publishes target information and health status messages.

---

## Sensor Manager

Acts as a local coordinator for Front Zone services.

Responsibilities include:

- Aggregating sensor information
- Monitoring local service health
- Publishing consolidated status updates

---

# Rear Zone

The Rear Zone represents services responsible for vehicle actuation.

---

## Brake Service

Simulates brake-related functionality.

The service receives commands and publishes brake status updates.

Future extensions may include braking state machines and fault
simulation.

---

## Lighting Service

Simulates rear lighting functions.

Responsibilities include:

- Status publication
- Command handling
- Diagnostic reporting

---

## Actuator Manager

Coordinates services operating within the Rear Zone.

The service acts as a single integration point between local
actuators and the rest of the platform.

---

# Cabin Zone

The Cabin Zone represents user-facing functionality.

---

## HMI Service

Provides a simplified Human Machine Interface layer.

The service receives information from other services and prepares it
for driver-facing presentation.

---

## Notification Service

Responsible for driver notifications.

Examples include:

- OTA notifications
- Health warnings
- Service failures

---

## Display Manager

Acts as the presentation coordinator for cabin-related information.

---

# Communication Backbone

All communication takes place through MQTT.

MQTT was selected because:

- It is lightweight
- It supports publish-subscribe communication
- It is easy to inspect during development
- It allows rapid prototyping

Although production vehicle platforms typically use automotive-specific
middleware such as SOME/IP or DDS, MQTT provides a practical foundation
for demonstrating SDV concepts.

---

# Service Ownership Principle

Every service owns its own responsibility.

Services should never directly manipulate another service's internal
state.

Instead, interactions must occur through published messages.

This design reduces coupling and improves scalability.

---

# Logging Strategy

Every service will produce structured logs.

A log entry should answer:

- What happened?
- When did it happen?
- Which service generated it?

Logs will be collected by the Logging Service and stored centrally.

---

# Health Monitoring Strategy

Every service publishes heartbeat messages at a fixed interval.

The Health Monitor maintains a heartbeat registry.

If heartbeats stop arriving within an expected period, the service
is considered unavailable.

This approach intentionally mirrors techniques used in distributed
systems and automotive platforms.

---

# OTA Strategy

OTA updates will be simulated rather than installing actual software.

Each service will maintain version metadata.

The OTA Manager will:

1. Publish an update request
2. Receive acknowledgements
3. Track progress
4. Confirm completion

This workflow demonstrates OTA orchestration concepts without requiring
complex package management infrastructure.

---

# Deployment Model

Every service runs inside its own Docker container.

Benefits include:

- Isolation
- Independent deployment
- Fault containment
- Consistent runtime environments

This approach also aligns with modern cloud-native development
practices that are increasingly influencing SDV platforms.

---

# Design Trade-Offs

Several simplifications were intentionally made.

MQTT is used instead of automotive middleware.

Docker containers are used instead of embedded deployment targets.

Sensor data is simulated rather than generated from physical hardware.

These decisions reduce development complexity while preserving the
architectural ideas that the project aims to demonstrate.

---

# Future Evolution

Possible future extensions include:

- DDS communication
- SOME/IP simulation
- Adaptive AUTOSAR concepts
- Sensor fusion services
- Real computer vision pipelines
- Fleet management simulation
- Remote diagnostics
- Digital twin integration

The architecture has been designed to allow these features to be added
without major structural changes.
# mini-zonalSDV

## 1. Project Overview

The Mini Zonal SDV Platform simulates a modern Software Defined Vehicle
architecture using zonal controllers and centralized compute services.

The project demonstrates:

- Zonal architecture
- Service-oriented communication
- OTA software updates
- Vehicle health monitoring
- Centralized logging
- Containerized deployment

The system is intended for educational and portfolio purposes while
following automotive-inspired software engineering practices.

---

## 2. Scope

The platform shall simulate:

- Front Zone Controller
- Rear Zone Controller
- Cabin Zone Controller
- Central Compute

The platform shall support:

- Inter-service communication
- Vehicle state management
- OTA update workflow
- System logging
- Health monitoring

The platform shall run on Linux using Docker containers.

---

## 3. Functional Requirements

### FR-001

The system shall provide a Front Zone Controller.

### FR-002

The Front Zone Controller shall host sensor services.

### FR-003

The system shall provide a Rear Zone Controller.

### FR-004

The Rear Zone Controller shall host actuator services.

### FR-005

The system shall provide a Cabin Zone Controller.

### FR-006

The Cabin Zone Controller shall host user-facing services.

### FR-007

The system shall provide a Central Compute node.

### FR-008

The Central Compute node shall maintain vehicle state.

### FR-009

The system shall support message exchange between services.

### FR-010

The system shall support publish-subscribe communication.

---

## 4. Communication Requirements

### CR-001

All services shall communicate through MQTT.

### CR-002

Messages shall be encoded using JSON.

### CR-003

Each service shall publish status information.

### CR-004

Each service shall subscribe only to required topics.

### CR-005

Message timestamps shall be included.

---

## 5. OTA Requirements

### OTA-001

The system shall maintain software versions.

### OTA-002

The OTA Manager shall distribute update requests.

### OTA-003

Services shall acknowledge update requests.

### OTA-004

Update status shall be reported.

### OTA-005

Version information shall be stored centrally.

---

## 6. Logging Requirements

### LOG-001

All services shall generate logs.

### LOG-002

Logs shall be collected centrally.

### LOG-003

Logs shall contain timestamps.

### LOG-004

Logs shall contain service identifiers.

### LOG-005

Logs shall be persisted to files.

---

## 7. Health Monitoring Requirements

### HM-001

Each service shall publish heartbeat messages.

### HM-002

The Health Monitor shall track heartbeats.

### HM-003

Missing heartbeats shall generate warnings.

### HM-004

The system shall report unhealthy services.

---

## 8. Non-Functional Requirements

### NFR-001

The system shall run on Linux.

### NFR-002

The system shall run inside Docker containers.

### NFR-003

The system shall be modular.

### NFR-004

The system shall support future service additions.

### NFR-005

The system shall be testable.

### NFR-006

The system shall support automated deployment.

---

## 9. Testing Requirements

### TEST-001

Unit tests shall be provided.

### TEST-002

Integration tests shall be provided.

### TEST-003

Communication tests shall be provided.

### TEST-004

OTA tests shall be provided.

### TEST-005

Health monitoring tests shall be provided.

---

## 10. Acceptance Criteria

The platform shall be accepted when:

- All services start successfully.
- MQTT communication functions correctly.
- OTA workflow executes successfully.
- Logs are collected centrally.
- Health monitoring detects failures.
- Integration tests pass.
- Documentation is complete.
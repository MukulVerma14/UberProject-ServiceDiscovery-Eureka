# 🚖 Uber Service Discovery (Eureka Server)

A centralized **Service Registry and Service Discovery** server built for the Uber microservices ecosystem using **Spring Cloud Netflix Eureka Server** and **Spring Boot**.

---

## 📌 Overview

In a distributed microservices architecture (such as the Uber backend), services like Driver Location, Ride Booking, Billing, and Notifications need to communicate dynamically with one another without hardcoded IP addresses and ports.

`UberServiceDiscovery` serves as the backbone lookup service where:
- Every microservice instance registers itself on startup.
- Services periodically send heartbeat signals to indicate health.
- Microservices and API Gateways query Eureka to dynamically discover healthy instances of target services for load balancing and routing.

---

## 🏛 Architecture Role

```
                     +---------------------------------------+
                     |         Eureka Service Registry       |
                     |            (Port: 8761)               |
                     +-------------------+-------------------+
                                         ^
              +--------------------------+--------------------------+
              | Registers / Heartbeats   | Registers / Heartbeats   | Registers / Heartbeats
              v                          v                          v
    +-------------------+      +-------------------+      +-------------------+
    |   Driver Service  |      |   Booking Service |      |  Payment Service  |
    +-------------------+      +-------------------+      +-------------------+
              ^                          ^                          ^
              +--------------------------+--------------------------+
                           Dynamic Service Lookup / RPC
```

---

## 🛠 Tech Stack

- **Java**: 21 (LTS)
- **Framework**: Spring Boot `4.0.1`
- **Cloud Library**: Spring Cloud `2025.1.0` (`spring-cloud-starter-netflix-eureka-server`)
- **Build Tool**: Gradle

---

## ⚙️ Configuration

The service configuration is defined in [`src/main/resources/application.yml`](src/main/resources/application.yml):

```yaml
spring:
  application:
    name: UberServiceDiscovery

server:
  port: 8761

eureka:
  instance:
    hostname: my-registry
  client:
    register-with-eureka: false  # Server does not register with itself
    fetch-registry: false        # Does not fetch registry cache
```

- **Port**: `8761` (Standard Eureka Server default port)
- **Standalone Mode**: `register-with-eureka` and `fetch-registry` are disabled so the Eureka server acts purely as the registry coordinator.

---

## 🚀 Getting Started

### Prerequisites

- **Java Development Kit (JDK)**: 21 or higher
- **Git** (optional, for version control)

### Running Locally

You can run the application directly using the Gradle wrapper:

#### Windows (cmd / PowerShell):
```powershell
.\gradlew.bat bootRun
```

#### Linux / macOS:
```bash
./gradlew bootRun
```

### Building and Running the JAR

1. **Build the artifact**:
   ```bash
   ./gradlew clean build
   ```
2. **Run the generated JAR file**:
   ```bash
   java -jar build/libs/UberServiceDiscovery-0.0.1-SNAPSHOT.jar
   ```

---

## 🖥 Eureka Dashboard

Once the application is running, open your browser and navigate to:

👉 **[http://localhost:8761](http://localhost:8761)**

The dashboard displays:
- System status and environment metrics.
- All actively registered microservice instances.
- Instance status (`UP`, `DOWN`, `OUT_OF_SERVICE`).
- Lease expiration and renewal rates.

---

## 🔌 Connecting Client Microservices

To register any other microservice with this Eureka Server, configure the client service as follows:

### 1. Add Eureka Client Dependency (Gradle)
```groovy
implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
```

### 2. Configure `application.yml` in Client Service
```yaml
spring:
  application:
    name: uber-booking-service  # Your microservice name

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
  instance:
    prefer-ip-address: true
```

---

## 📁 Project Structure

```text
UberServiceDiscovery/
├── gradle/wrapper/                         # Gradle wrapper files
├── src/
│   ├── main/
│   │   ├── java/com/example/uberservicediscovery/
│   │   │   └── UberServiceDiscoveryApplication.java  # @EnableEurekaServer Entry Point
│   │   └── resources/
│   │       └── application.yml             # Eureka server configurations
│   └── test/
│       └── java/com/example/uberservicediscovery/
│           └── UberServiceDiscoveryApplicationTests.java
├── build.gradle                            # Dependencies and build configuration
├── gradlew / gradlew.bat                   # Gradle build scripts
└── settings.gradle                         # Project metadata
```

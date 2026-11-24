
## 1. System Overview

The Intelligent Pool Table Framework consists of two main components:

1. **Central Unit** – A local server deployed within the pool club's LAN. It aggregates table-state data from multiple pool tables, stores game data, and provides a website and REST API.
2. **Table Unit** – An individual hardware unit installed at each pool table. It uses a Raspberry Pi and a connected camera to detect and process the state of the table.

The components communicate over the pool club's local Wi-Fi network using IPv4.

The Central Unit initiates communication with individual Table Units through periodic polling.

The target deployment supports **6–15 Table Units per Central Unit**.

## 2. System Architecture

```mermaid
flowchart TB
    subgraph LAN["Pool Club - Local Network (Wi-Fi / IPv4)"]
        subgraph Central["Central Unit - Local Server"]
            App["Central Server"]
            Website["Website"]
            API["REST API :8001"]
            DB[("Game State Database")]

            App --> Website
            App --> API
            App --> DB
        end

        subgraph Tables["Individual Table Units"]
            T1["Table Unit 1"]
            T2["Table Unit 2"]
            TN["Table Unit 6-15"]
        end

        Central -->|"REST polling"| T1
        Central -->|"REST polling"| T2
        Central -->|"REST polling"| TN

        T1 -->|"Table state data"| API
        T2 -->|"Table state data"| API
        TN -->|"Table state data"| API
    end
```

Each Table Unit performs image processing and table-state detection locally. Only the resulting structured table-state data is transmitted to the Central Unit, not camera images.

## 3. Table Unit - Hardware and Software

Each pool table has an individual Table Unit with the following configuration:

| Component             | Specification                               |
| --------------------- | ------------------------------------------- |
| Hardware              | Raspberry Pi 3B+                            |
| Camera                | Connected camera, pointed at the pool table |
| Operating System      | Raspberry Pi OS 6.3                         |
| Image processing      | OpenCV                                      |
| Network               | Wi-Fi, IPv4                                 |
| IP assignment         | DHCP reservation                            |
| REST API port         | `8002`                                      |
| Table-state detection | Performed locally                           |

### 3.1 Responsibilities

- Capture visual information through the connected camera.
- Process camera images locally using OpenCV.
- Detect the current state of the pool table.
- Expose a REST API on port `8002`.
- Respond to polling requests from the Central Unit.
- Provide a calibration endpoint.
- Return structured table-state data instead of transmitting images.

### 3.2 Table Unit Architecture

```mermaid
flowchart TB
    Camera["Camera"]
    Capture["Image Capture"]
    CV["OpenCV Image Processing"]
    Detection["Table State Detection"]
    State["Structured Table State"]
    API["Table Unit REST API :8002"]

    Camera --> Capture
    Capture --> CV
    CV --> Detection
    Detection --> State
    State --> API
```

All camera-related processing and table-state detection happen locally on the Raspberry Pi.

## 4. Central Unit - Server Infrastructure

The Central Unit is a local machine deployed within the pool club's LAN.

| Component        | Specification                     |
| ---------------- | --------------------------------- |
| Deployment       | Local machine                     |
| Operating System | OS-neutral                        |
| Application      | Central Server                    |
| Web Interface    | Website                           |
| REST API port    | `8001`                            |
| Database         | Stores table states for each game |
| Target capacity  | 6–15 Table Units                  |

### 4.1 Responsibilities

- Aggregate table-state data from multiple Table Units.
- Poll individual Table Units every 6–7 seconds.
- Initiate calibration through the website.
- Store table-state history associated with individual games.
- Provide a website for interacting with the system.
- Expose a REST API on port `8001`.
- Coordinate communication with all registered Table Units.

## 5. Network Infrastructure

All components operate within the same pool club's local network.

| Property                | Configuration      |
| ----------------------- | ------------------ |
| Network protocol        | IPv4               |
| Wireless connectivity   | Wi-Fi              |
| IP assignment           | DHCP reservations  |
| Communication initiator | Central Unit       |
| Central Unit API port   | `8001`             |
| Table Unit API port     | `8002`             |
| Communication method    | HTTP/REST over LAN |

The Central Unit accesses each Table Unit using its reserved IPv4 address.

## 6. Communication and Polling

The Central Unit periodically polls each registered Table Unit.

**Polling interval:** approximately 6–7 seconds per table.

The Table Unit continuously performs image processing independently of the polling cycle. The Central Unit retrieves the latest available detected state when polling.

### 6.1 Communication Sequence

```mermaid
sequenceDiagram
    participant C as Central Unit
    participant T as Table Unit
    participant CV as OpenCV / Detection
    participant DB as Game Database

    Note over T,CV: Continuous local image processing

    loop Every 6-7 seconds per table
        C->>T: GET table state (:8002)
        T->>T: Retrieve latest detected state
        T-->>C: Structured table-state response
        C->>DB: Store table state for active game
    end
```

No camera images are transferred between the Table Unit and Central Unit as part of the defined data exchange.

## 7. Calibration

Calibration is initiated through the Central Unit's website.

The intended calibration workflow is:

1. The user opens the website.
2. The user initiates calibration for a selected Table Unit.
3. The Central Unit sends a calibration request to the selected Table Unit.
4. The Table Unit performs its calibration procedure.
5. The Table Unit returns the calibration result.

Calibration is performed once at startup, rather than periodically during normal operation.

## 8. Game State Storage

The Central Unit stores detected table states associated with individual games.

The Table Units are responsible for detecting the table state, while the Central Unit is responsible for collecting and persisting the resulting data.

### 8.1 Data Flow

```mermaid
flowchart TB
    T1["Table Unit 1"]
    T2["Table Unit 2"]
    TN["Table Unit N"]

    API["Central REST API :8001"]
    DB[("Central Database")]

    G1["Game 1 - Table 1"]
    G2["Game 2 - Table 2"]
    GN["Game N - Table N"]

    T1 --> API
    T2 --> API
    TN --> API

    API --> DB
    DB --> G1
    DB --> G2
    DB --> GN
```

The exact database schema and game lifecycle management are not yet specified.

## 9. Deployment Topology

One Central Unit manages multiple Table Units within a single pool club.

| Component        | Quantity              |
| ---------------- | --------------------- |
| Central Unit     | 1 per pool club       |
| Table Units      | 6–15 per Central Unit |
| Raspberry Pi 3B+ | 1 per Table Unit      |
| Camera           | 1 per Table Unit      |
| Central database | 1 instance            |

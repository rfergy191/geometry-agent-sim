# geometry-agent-sim

A comprehensive simulation environment designed for modeling and testing autonomous agents in complex geometric environments. This repository provides the framework for real-time routing, detailed point-cloud visualization, custom script execution, and robust endpoint communication validation.

## ✨ Features

*   **Real-Time Routing:** Simulate agent movement and pathfinding within the simulated geometry.
*   **Point-Cloud Visualization:** Render and display geometric data in real-time using WebGL for immersive observation.
*   **Script Execution:** Execute custom scripts on agents to simulate dynamic behavior and logic.
*   **Endpoint Communication Validation:** Validate the integrity and success of communication between simulated agents and external endpoints.
*   **Simulation Framework:** An integrated system for spawning, controlling, and monitoring agent behaviors.
*   **Extensive Testing:** A rich suite of unit, integration, and end-to-end tests ensuring the stability and correctness of core logic and agents.
*   **Data and Setup Control:** Tools for managing environmental parameters and simulating control stimuli.

## 🚀 Setup

This project is containerized and relies on Node.js and Docker for execution and environment setup.

### Prerequisites

*   Node.js (LTS recommended)
*   Docker

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/rfergy191/geometry-agent-sim.git
    cd geometry-agent-sim
    ```

2.  **Build and run the Docker image:**
    Follow the instructions in the `Dockerfile` to build and launch the required simulation environment containers.
    ```bash
    docker-compose build
    docker-compose up -d
    ```

3.  **Run Tests:**
    All core functionality, tests, and validation routines can be executed against the simulated environment.
    ```bash
    npm test
    ```

## ⚙️ Usage

The system provides multiple entry points through its scripts and core modules, allowing interaction with different aspects of the simulation:

*   **Agent Control (`src/agent_simulation.js`):** Control the agents and initiate routing tasks.
*   **Service Workers (`src/core/service_worker.js`):** Manages background tasks and streaming data collection for agents.
*   **Visualization (`src/core/webgl_point_cloud_previewer.js`, `src/perspective_snapshot.js`):** Interact with the real-time point-cloud rendering system.
*   **Scripting (`src/path/agent_script.mjs`, `src/auth_script.js`):** Execute pre-defined logic and access sensitive permissions.
*   **API Handling (`src/api/api_handler.js`):** Validate data transmission protocols and external endpoint connections.

## 🧪 Testing

The repository contains comprehensive tests to validate the system's functionality, data parsing, and integrity. Running the tests ensures the reliability of the simulation layer.

Check the `/tests` directory for various test suites:
*   **End-to-End Checks:** `tests/mcp_e2e_test.js`, `tests/uri_resolver_test.js`
*   **Script Verification:** `tests/node_script.js`, `tests/import_test.js`
*   **Schema and Validation:** `tests/ajv_schema_test.js`
*   **Benchmarking:** `tests/benchmark_test.js`

All tests should be executed using an appropriate testing framework.
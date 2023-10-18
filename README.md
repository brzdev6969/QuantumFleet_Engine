# QuantumFleet_Engine

A comprehensive agent management system handling scheduling, deployment workflow, and dynamic session tracking for networked applications. QuantumFleet_Engine provides the backend services and user interface layers necessary to orchestrate, deploy, and monitor the state of networked fleet agents.

## Features

The QuantumFleet_Engine system is designed for robust, secure, and dynamic management of distributed agents. Key functionalities include:

*   **Agent Orchestration:** Core management of fleet agents, including loading plugins and utilizing modular capabilities.
*   **Scheduling System:** Advanced scheduling capabilities to define, manage, and execute complex deployment workflows.
*   **Dynamic Session Tracking:** End-to-end tracking and transcription services to monitor dynamic application sessions.
*   **Secure Deployment Workflow:** A managed workflow for agent deployment and configuration, incorporating approval gates.
*   **API and Network Handling:** Secure network communication and integration handlers using standardized protocols (e.g., MSW).
*   **Data Structure Management:** Schema definition for persistent data (datasets and metrics) related to agent states and operational history.
*   **Security and Compliance:** Integrated components for security auditing and utilizing JSON Web Encryption (JWE) for sensitive data processing.
*   **Intuitive UI:** Responsive user interfaces for managing deployments, viewing session transcripts, and interacting with agent management options.

## Architecture and Components

The engine is divided into modular core systems responsible for orchestration, data persistence, security, and user interaction.

### Core Services

*   **Fleet Agent Management (`fleet_agents.ts`):** Manages the lifecycle and status of all networked agents.
*   **Scheduler and Process Management (`schedule_buttons.ts`, `process_lock.ts`):** Handles complex job scheduling and ensures concurrent deployment protection via resource locking.
*   **Session Tracking and Broadcasting (`session_transcript_service.ts`, `broadcast_model.ts`):** Manages the real-time aggregation and dissemination of dynamic session data.
*   **Deployment Pipeline (`approval_gate.ts`, `deploy_dialog.tsx`):** Implements secured, multi-stage deployment processes requiring explicit approval.
*   **Data Persistence (`dataset_schema.ts`, `smtp_schema.ts`):** Defines the stable database structure for storing agent configurations, dataset metrics, and system events.

### User Interface

The system exposes several UI elements, managed via dedicated React components, to facilitate agent management:

*   Interactive context menus for action selection (`context_menu.tsx`).
*   Custom selection controls (`native_select.tsx`).
*   Dashboard views and session visualization components (`carousel_context.tsx`, `page_icon.tsx`).

## Setup and Installation

This project is designed to be run in a TypeScript environment. Installation requires appropriate tooling for managing dependencies and running tests.

### Prerequisites

*   Node.js (LTS recommended)
*   npm or yarn

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/brzdev6969/QuantumFleet_Engine.git
    cd QuantumFleet_Engine
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  Run tests to ensure the system integrity:
    ```bash
    npm test
    ```

### Usage

Interaction with the `QuantumFleet_Engine` is primarily facilitated through managing agent deployments, setting schedules, and viewing dynamic session transcripts using the provided dashboard interface and API endpoints defined by `msw_handlers.ts`. Deployment actions trigger the robust approval workflow handled by the approval gate.
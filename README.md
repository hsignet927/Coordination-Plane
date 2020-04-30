# Coordination-Plane

A system for managing agent workflow states, coordinating transitions, sharing artifacts, and serving live timelines between interconnected services.

## Overview

Coordination-Plane is a centralized platform designed to manage complex agent workflows by providing mechanisms for state management, transition handling, artifact sharing, and real-time timeline visibility. It acts as a coordination layer enabling disparate services to interact seamlessly by handling the complex states and handoffs required in agent-based operational environments.

## Features

*   **Workflow State Management:** Comprehensive tracking and management of agent workflow states across various services.
*   **Coordination and Transition Handling:** Defined mechanisms for coordinating transitions between agent steps and robust handling of workflow state changes.
*   **Artifact Sharing:** Facilitates the sharing and exchange of necessary artifacts among interconnected services and agents.
*   **Live Timeline Serving:** Provides a functional interface for viewing live, real-time timelines of agent activities and transitions.
*   **Service Interconnection:** Functions as the hub for connecting and coordinating interactions between different components and services.

## System Architecture and Components

This repository contains the source code and configuration for interconnected microservices responsible for specific coordination functions:

*   **Service Layer:** Components manage core logic, including `clusters_service.ts`, artifact parsers, and interaction points for different external systems (e.g., Zalo integration).
*   **State Management & Handlers:** Logic focuses on managing state transitions and state setters (e.g., `change_transition_handler.ts`, `set_start_node.tsx`).
*   **UI and Interaction:** Components handle client-side state and visualization (e.g., `live_timeline.tsx`, `ascii_cursor.tsx`, `share_agent_dialog.ts`).
*   **Testing and Utilities:** Extensive unit and integration tests ensure the reliability of workflow handling and serialization (`*-test.ts` files).
*   **Data Management:** Utilities exist for configuring service behavior (`i18n_config.ts`) and persisting data structures (e.g., `schema_writer.test.ts`).

## Setup Instructions

### Prerequisites

Ensure you have Docker installed, as this project defines a containerized setup environment.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/hsignet927/Coordination-Plane.git
    cd Coordination-Plane
    ```

2.  Build and run the application via Docker.

    A comprehensive `Dockerfile` is provided to package the necessary environment and dependencies.

    ```bash
    docker-compose up --build
    ```

*Note: The full set of coordinated services are brought online via the Docker setup.*
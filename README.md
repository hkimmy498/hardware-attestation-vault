# hardware-attestation-vault

Provides low-level drivers and cryptographic implementations for binding platform identity and monitoring hardware states via Trusted Platform Module (TPM) and Secure Platform Data Model (SPDM) protocols.

This repository contains the core components necessary for platform hardware monitoring, cryptographic binding, and interaction with system-level attributes necessary for robust hardware attestation.

## Overview

The `hardware-attestation-vault` project addresses the need for granular, cryptographically secured monitoring and identity verification of underlying hardware. It operates at a low level, interfacing directly with hardware capabilities exposed through protocols like TPM and SPDM.

The system focuses on three main areas:
1. **Hardware Interaction:** Providing drivers and functions to monitor specific hardware states (e.g., GPU operations, memory map control).
2. **Cryptographic Implementations:** Handling low-level cryptographic operations, especially concerning SPDM protocols.
3. **Platform Binding:** Establishing a link between the measured hardware state and verifiable platform identity using TPM roots.

## Features

*   **TPM Integration:** Provides modules for interacting with TPM-related parameters and defining platform identity via measured states.
*   **SPDM Protocol Support:** Implements functionality necessary for securing and managing hardware state using the SPDM protocol.
*   **Hardware State Monitoring:** Enables monitoring and tracking complex hardware states, including graphics and memory mapped unit access.
*   **Low-Level Drivers:** Contains optimized, low-level modules for direct hardware interface and execution.
*   **Cryptographic Utilities:** Implements core cryptographic functions required for securing attestation policies.
*   **System Configuration Data:** Contains JSON fixture data and specifications for system setup and metadata linkage.

## Architecture

The repository is structured to separate high-level specifications from low-level driver and cryptographic implementations, ensuring modularity and fine-grained control over hardware access:

*   **Core Attestation:** Central modules defining the platform's identity (`src/core/attestation.h`), SPMD protocol specifics (`src/core/spdm_internal.h`), and fundamental cryptographic operations (`src/core/crypto/spdm_common_lib.h`, `src/core/spdm_crypto.c`).
*   **Hardware Layer:** Drivers and access functions for specific hardware devices, handling GPU and memory mapping operations (`src/core/hardware/kgmmu_gpu_operations.c`, `src/core/hardware/ctrl2080rc_h`).
*   **Network Interaction:** Modules for communicating hardware state over established protocols, including specific memory bus protocols (WMBUS) (`src/network/wmbus_driver_definitions.c`).
*   **Utilities:** Essential helper functions, mathematical calculations, and directory listing tools (`src/utils/gcd_calculation.c`, `src/utils/ns_env.c`, etc.).

## Setup and Compilation

Since this project deals with low-level drivers and hardware interaction, proper compilation often requires access to specific system headers and potentially proprietary device information.

### Prerequisites

*   A Linux-based environment (likely embedded or bare metal).
*   A compatible cross-compiler toolchain.
*   Libraries supporting custom cryptographic operations.

### Build Instructions

The project structure involves C sources and associated utilities. Compilation typically follows standard cross-compilation commands for your target environment, linking against the required kernel interfaces if embedded.

*(Note: Specific Makefiles or build scripts are not provided, but compilation focuses on navigating the source tree and linking `src/*.c` files.)*

## Usage

Hardware state and attestation data are accessed and configured via external data files, ensuring policy data is separable from implementation logic:

*   **`specification.json`:** Defines the overall architecture, parameters, and requirements for the attestation scheme.
*   **`data_fixture.json` / `image_data.json`:** Provides specific platform measurement data, hardware characteristics, and configuration required for binding platform identity.
*   **Internal Functions (`src/core/*.c`, `src/crypto/*.c`):** Custom built-in functions are called during runtime to report hardware status, execute cryptographic bindings, and initiate remote attestations via TPM and SPDM mechanisms.
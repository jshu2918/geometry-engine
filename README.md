# geometry-engine

A high-performance C++ engine for real-time geometric processing, transformation logic, and runtime state management.

The `geometry-engine` is designed to handle complex geometric computations with high efficiency, supporting real-time processing of dynamic shapes, spatial transformations, and runtime state handling necessary for applications requiring tight performance constraints.

## Features

*   **High-Performance Processing:** Built in C++ for maximum runtime efficiency in geometric calculations.
*   **Geometric Transformation:** Core logic dedicated to handling spatial transformation matrices and operations.
*   **Real-Time State Management:** Mechanisms implemented for tracking and managing dynamic runtime geometric states.
*   **Modular Design:** Utilizes a structure defining distinct modules for spatial data, coordinate systems, and network interaction.
*   **Network & I/O Handling:** Includes components for reading, parsing, and outputting geometric data via network protocols.
*   **Performance Profiling:** Incorporated tools and logic to track workload and performance metrics within the engine.

## Getting Started

Since this is a C++ engine, the following steps are required to compile and run the project:

1.  **Prerequisites:**
    *   A C++ compiler (e.g., GCC, Clang, MSVC) supporting modern C++ standards (C++11 or newer).
2.  **Setup:**
    *   Clone the repository:
        ```bash
        git clone https://github.com/jshu2918/geometry-engine.git
        cd geometry-engine
        ```
3.  **Compilation:**
    *   Compile the source files using your preferred C++ build system (e.g., CMake or direct compilation commands).

## Structure

The repository is structured into logical components:

*   **`src/core/`**: Contains the core geometric processing logic, module design, state management, and fundamental operations (e.g., `m_bbox.cpp`, `contractionstate.cxx`, `mesh_utilities.cpp`).
*   **`src/network/`**: Implements components for handling network communication, such as lexers, URL pattern components, HTTP parsing, and output management.
*   **`src/utils/`**: Houses helper functions, mathematical quantizers, and internal stream management utilities (e.g., `gx_functions.h`, `rabitq_quantizer.hpp`).
*   **`tests/`**: Includes unit and benchmark tests to ensure the correctness and stability of the engine components.
*   **Configuration/Data:** Files like `gpg_data.json` and `scenario_test.json` handle specific run data or configuration scenarios.
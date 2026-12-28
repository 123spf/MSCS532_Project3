# ResourcesNow: Community Resource Locator

## Project Overview

ResourcesNow is a location-based community resource locator designed to help users find nearby walkable services, including food banks, housing shelters, and medical clinics. Built as an iterative optimization prooof of concept, the core engine prioritizes low memory usage and fast query response times for memory-constrained mobile devices using only Python's standard library.

## Project Status

Academic proof of concept (Phase 3), developed for **MSCS-532-B01 (Algorithms and Data Structures)** at the University of the Cumberlands. All core engine modules, automated tests, and cross-phase benchmarks are implemented and runnable locally via the command line.

## Technologies Used

* **Language:** Python 3.8+
* **Dependencies:** Python standard library only (no third-party packages required)

## Key Features

* **Nearby Service Lookup:** Searches community resources within configurable walkable distance presets (such as `0.5 mi` and `1.5 mi`) and returns matches sorted by proximity.
* **GPS Input Validation:** Validates coordinate inputs inside `calculate_distance()` before running distance calculations.
* **Reproducible Synthetic Dataset:** Generates repeatable test coordinates and service catalogs using `random.seed(42)` for consistent testing and benchmarking.
* **Automated Test Suite & Benchmarks:** Includes a 10-case validation suite and a cross-phase benchmark script measuring runtime, peak memory, and cache speedup.

## Technical Decisions

* **Dictionary Catalog & Tuples (`RESOURCE_CATALOG`):** Replaced parallel lists from earlier phases with a dictionary for $O(1)$ average-case lookups, storing each entry as a compact `(name, resource_lat, resource_lon)` tuple to reduce memory overhead.
* **In-Place Randomized Quicksort:** Replaced Phase 1 Merge Sort and Phase 2 Bucket Sort + Heapsort with in-place Randomized Quicksort on `(distance, name)` matches. This achieves expected $O(n \log n)$ time and $O(\log n)$ call-stack space while eliminating Bucket Sort's linear auxiliary memory overhead.
* **Bounded Rounded-GPS LRU Cache:** Applied `@lru_cache(maxsize=64)` with three-decimal-place GPS coordinate rounding (roughly `0.07 miles`) to speed up repeated queries from nearby locations while keeping memory bounded. Calling `add_resource()` clears the cache to prevent stale query results.
* **Live Euclidean GPS Distance:** Implemented straight-line distance in miles inside `calculate_distance()` as a lightweight local calculation suitable for short walkable radii without external mapping dependencies.

## Repository Structure

* `resources_now.py`: Core engine (dictionary catalog, GPS distance calculation, coordinate validation, LRU cache, and Randomized Quicksort).
* `data_generator.py`: Reproducible synthetic GPS dataset generator (`random.seed(42)`) and walkable radius preset demo.
* `test.py`: 10-case automated test suite covering distance boundaries, GPS validation, cache eviction, and 5,000-resource sorting.
* `benchmark.py`: Cross-phase benchmark suite measuring sorting runtime (ms), peak memory (KB), and cache speedup.

## Testing and Results

### Automated Validation
All **10 automated test cases** in `test.py` pass, verifying boundary conditions, GPS coordinate validation, LRU cache eviction behavior, and sorting correctness on a 5,000-resource stress test.

### Sorting Peak Memory Comparison ($n = 10,000$)

| Phase & Algorithm | Uniform Data Peak Memory | Clustered Data Peak Memory | Phase 3 Memory Reduction |
| :--- | :--- | :--- | :--- |
| **Phase 1:** Merge Sort | `78.3 KB` | `78.3 KB` | 97.3% lower in Phase 3 |
| **Phase 2:** Bucket Sort + Heapsort | `886.5 KB` | `847.2 KB` | 99.8% lower (uniform) |
| **Phase 3:** In-Place Randomized Quicksort | `2.1 KB` | `2.1 KB` | Baseline (current engine) |

### Phase 3 Runtime & Cache Performance

| Metric | Dataset Size | Measured Result |
| :--- | :--- | :--- |
| **Cold Sort Runtime (Uniform)** | $n = 10,000$ | `22.20 ms` (under 100 ms interactive threshold) |
| **Cold Sort Runtime (Clustered)** | $n = 10,000$ | `67.53 ms` (under 100 ms interactive threshold) |
| **Uncached Query (Cache Miss)** | $n = 1,000$ | `1.5433 ms` |
| **Cached Query (Cache Hit)** | $n = 1,000$ | `0.0083 ms` (**186.1x speedup**) |

## Installation and Usage

No external packages or virtual environment installs are required. Ensure **Python 3.8 or higher** is installed, then clone the repository and run any script directly:

```bash
git clone [https://github.com/123spf/MSCS532_Project3.git](https://github.com/123spf/MSCS532_Project3.git)
cd MSCS532_Project3

# Run the 0.5 mi and 1.5 mi walkable preset demo
python3 data_generator.py

# Run the 10-case automated test suite
python3 test.py

# Run Phase 1-3 speed, memory, and cache benchmarks
python3 benchmark.py
```

## Limitations and Future Improvements

### Current Limitations
* **Synthetic In-Memory Data:** Resource records are generated synthetically and stored in memory rather than persisted in a database.
* **Straight-Line Distance Approximation:** Euclidean distance approximates short walkable distances well, though it does not account for Earth curvature over wide regions or real street networks and pedestrian routes.
* **Command-Line Interface Only:** Interaction currently happens through local Python scripts rather than a web or mobile client.

### Planned Improvements
* Migrate the resource catalog from an in-memory dictionary to a persistent **SQL database** (SQLite or PostgreSQL) to support real-world community directories.
* Expose search and resource-management endpoints through a **Python REST API** (such as FastAPI or Flask) with input validation and automated test coverage.
* Replace or supplement Euclidean distance with geodesic (Haversine) distance or spatial indexing for broader geographic accuracy.

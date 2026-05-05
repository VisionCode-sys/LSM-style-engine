# LSM-style-engine

## Project Structure

```
LSM-style-engine/
├── CMakeLists.txt          # CMake build configuration
├── README.md               # Project overview and file structure
├── main.c                  # Application entry point
├── engine.c                # Core engine logic for the database
├── engine.h                # Engine interface definitions
├── bptree.c                # Core B+ tree implementation
├── bptree.h                # B+ tree interface definitions
├── bpt_disk.c              # Disk storage operations for B+ tree
├── bpt_disk.h              # Disk storage interface for B+ tree
├── page.c                  # In-memory page management
├── page.h                  # Page management interface
├── page_layout.h           # On-disk page layout definitions
├── file_header.c           # File header processing
├── file_header.h           # File header definitions
├── indexhash.c             # Hash index data structure
├── indexhash.h             # Hash index interface
├── process.c               # Request and process coordination
├── process.h               # Process management interface
├── processrecord.h         # Definition of operation records
├── wal_bpt.c               # Write-Ahead Log support for B+ tree
├── wal_bpt.h               # WAL interface for B+ tree
├── wal_process.c           # WAL processing and management
└── wal_process.h           # WAL management interface
```

## File Overview

- `main.c`
  - The application entry point. Connects engine components and handles initialization.

- `engine.c` and `engine.h`
  - Implement the main database engine layer for insert, search, and update operations.

- `bptree.c` and `bptree.h`
  - Provide the B+ tree data structure for indexed storage and fast lookups.

- `bpt_disk.c` and `bpt_disk.h`
  - Handle persistent storage and retrieval of B+ tree pages on disk.

- `page.c` and `page.h`
  - Manage in-memory pages, including loading, caching, and eviction.

- `page_layout.h`
  - Defines the on-disk page format for durability and compatibility.

- `file_header.c` and `file_header.h`
  - Manage the file header structure containing essential metadata.

- `indexhash.c` and `indexhash.h`
  - Implement a hash index structure to accelerate record access.

- `process.c` and `process.h`
  - Coordinate request execution and internal process handling.

- `processrecord.h`
  - Defines the record format used to store details about each operation.

- `wal_bpt.c` and `wal_bpt.h`
  - Implement Write-Ahead Logging for B+ tree operations to support recovery.

- `wal_process.c` and `wal_process.h`
  - Manage WAL lifecycle tasks such as logging and recovery.

## Maintenance Notes

- The current structure separates key layers: storage, paging, data structures, and logging.
- If the project grows, consider organizing files into subdirectories like `src/`, `include/`, and `wal/`.
- Keep each file focused on one layer to simplify maintenance and testing.

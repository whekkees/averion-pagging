# AVERION OS — Paging

Implementation of basic paging for 32-bit x86.

## Features

- Page Directory (1024 entries)
- Page Table (1024 entries)
- 4 KiB page size
- Identity mapping of the first 4 MiB
- Paging activation via CR3 and CR0 (PG bit)

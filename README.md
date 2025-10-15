# Deployment Repo

> **Warning:**  
> This repository uses Git submodules for the Frontend and Backend.  
> To avoid errors, follow the instructions below carefully.

## Setup Instructions

1. **Clone the repository with submodules:**
   ```sh
   git clone --recurse-submodules https://github.com/Hitchhiker-s-Guide-to-Arraial/deployment.git
   ```
   If you already cloned without `--recurse-submodules`, run:
   ```sh
   git submodule init
   git submodule update
   ```

2. **Update submodules (Frontend & Backend):**
   ```sh
   git submodule update --remote
   ```

---

You are now ready to start working with the project!
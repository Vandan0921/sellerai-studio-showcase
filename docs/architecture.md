# SellerAI Studio — Architecture Overview

This document describes the modular design and data flow of SellerAI Studio without exposing private source code.

## High-Level Design

SellerAI Studio is a single-user, local-first Windows desktop application built with Python and CustomTkinter. All UI views, AI inference, image processing, business calculations, and database reads/writes execute locally on the user's machine. There is no remote backend service or external inference API.

## System Flow Diagram

```mermaid
flowchart TD
    Shell["Application Window and Sidebar Router"]
    Pages["9 Registered Desktop Views"]
    Threads["Background Worker Threads"]
    Service["Image Pipeline Service"]
    BG["Background Remover (U2Net)"]
    Prompts["Style Prompt Builder"]
    Gen["SDXL + ControlNet Canny"]
    Up["Real-ESRGAN 2x Upscaler"]
    Calc["Shipping and Profit Calculators"]
    DB["SQLite Database"]
    Disk["Local Models and Output Folders"]

    Shell --> Pages
    Pages --> Threads
    Pages --> Calc
    Pages --> DB
    Threads --> Service
    Threads --> BG
    Service --> BG
    Service --> Prompts
    Service --> Gen
    Service --> Up
    Service --> DB
    Service --> Disk
    Gen --> Disk
    Up --> Disk
```

## Module Responsibilities

### Desktop Shell and Navigation (`ui/`)
- Hosts the main dark-themed window, a collapsible hierarchical sidebar (Dashboard, AI and Content, Image Tools, Operations, and Settings), and a content area.
- Pre-creates all 9 views once at startup and toggles visibility on navigation to keep switching fast.
- Includes dedicated views for the dashboard, AI product studio, background replacer, badge/frame/watermark editor, batch resizer, shipping calculator, profit calculator, settings, and project gallery.
- Uses Windows Explorer integration when opening output folders from the project gallery.

### Service Layer (`services/`)
- Acts as the coordinator between the AI Product Studio view, the local AI modules, file storage, and SQLite.
- Loads heavy AI libraries lazily and suppresses noisy terminal progress output so third-party libraries do not interfere with the desktop UI.
- Exposes high-level operations for model initialization, checking whether model files exist locally, retrieving style presets, fetching recent projects, and running the end-to-end photo pipeline.
- *Status note:* The dedicated file-helper and export modules are currently in progress and will handle folder setup, image saving/loading, temp cleanup, and multi-platform export presets.

### AI and Computer Vision Layer (`ai/`)
- **Background Remover:** Wraps the local U2Net model via `rembg` to produce transparent RGBA product cutouts from file paths or in-memory images.
- **Prompt Builder:** Maps 6 preset photography styles to curated studio prompts, builds a fixed negative prompt to suppress artifacts, and adds product-identity reinforcement wording for ControlNet guidance.
- **Image Generation:** Loads SDXL Base 1.0 and ControlNet Canny strictly from local disk, chooses half precision on CUDA GPUs or full precision on CPU, extracts Canny edge conditioning maps (using `controlnet_aux` with an automatic OpenCV fallback), generates requested batches, and supports explicit memory unloading.
- **Upscaler:** Loads Real-ESRGAN `x4plus` weights locally for optional 2x output enhancement and applies a runtime compatibility shim so `basicsr` and `realesrgan` work on newer Torchvision releases.
- **ControlNet helper placeholder:** A separate standalone helper module exists only as a stub; active ControlNet loading and edge preprocessing live inside the main image generation module.
- **Background Remover (standalone UI):** A separate standalone background-remover view module is currently empty; background removal is actively accessed through the Background Replacer and the AI Product Studio pipeline.

### Non-AI Image Utilities (inside `ui/`)
- **Background Replacer:** Runs background removal on a worker thread, composites cutouts over preset or custom solid colors, and saves transparent PNG or composited image files (note: JPEG saving expects an RGB conversion rather than RGBA).
- **Badge, Frame, and Watermark Editor:** Uses Pillow for rendering borders (solid, gradient, neon glow, double border), shaped badges (rounded rectangle, pill, circle, star), and transparent text watermarks across 9 anchor points. Uses a Tkinter Canvas for live preview and drag-and-drop repositioning, scaling preview drag coordinates back to full-resolution coordinates on export.
- **Batch Resizer:** Resizes multiple images on a background thread with Lanczos resampling and lowers JPEG quality iteratively in steps of 5 (from 95 down to 10) until each file fits beneath a user-defined KB ceiling.

### Business Calculators (`calculators/`)
- **Shipping Calculator:** Calculates volumetric weight using package dimensions divided by 5000, selects the higher of actual or volumetric weight as billable weight, applies base weight slabs, extra-weight rates, and optional COD charges across Delhivery, BlueDart, Shiprocket, and DTDC, and ranks couriers by total cost.
- **Profit Calculator:** Models marketplace commissions, fixed fees, and GST charged on marketplace fees across Amazon, Flipkart, Meesho, Shopify, and Direct sales. Optionally separates GST from a GST-inclusive selling price, reports net profit and margin percentage, and compares platforms side by side. Also includes a binary-search solver for finding the minimum selling price for a target margin (not yet connected to the UI).

### Local Data Layer (`database/`)
- Uses Python's embedded SQLite engine with three application tables:
  - **Settings:** Stores selected theme, image dimensions, default batch count, and model/output folder paths. Includes lightweight column checks on read to add newer columns automatically if missing.
  - **Projects:** Stores product name, source image path, and creation timestamp.
  - **Generated Images:** Stores image paths, timestamps, and a project reference ID.

## Data Flow and Concurrency

1. **Startup:** The app window initializes folders and database tables, constructs the sidebar and all views, and opens the dashboard.
2. **Model Initialization:** When triggered from Settings, model loading runs on a background daemon thread. Progress messages update the bar and status indicators safely on the main UI thread.
3. **AI Generation:** Clicking Generate starts a daemon thread that calls the service layer. Each step sends progress messages back to the main thread to update the chat-style status log, elapsed timer, and progress bar. Users can request cancellation, which halts processing between progress callbacks.
4. **Interactive Editing:** Badge previews render off the main thread and redraw on the Tkinter Canvas using a stored scale factor. Drag events update coordinates normalized to the full-size working image so exported files match the preview layout.
5. **Local Calculations:** Shipping and profit recalculations run synchronously on key release and dropdown changes because the arithmetic is lightweight.

## Offline Setup and Environment Constraints

- A separate setup helper downloads SDXL Base 1.0, ControlNet Canny SDXL, Real-ESRGAN `x4plus`, and `u2net` ONNX weights once into local storage so generation works offline afterward.
- Platform notes: Opening folders from the project gallery relies on Windows Explorer, and badge/watermark font rendering defaults to Windows Arial font files (with a fallback default font for watermarks).

## Known Limitations (In Progress)

- File-helper and export service modules are not yet finalized in the current private repository snapshot.
- Project creation does not yet pass back the newly inserted row ID, so linking generated images to individual projects still uses a temporary fixed ID in the current snapshot.
- The dashboard's generated-image counter is a placeholder and its last-activity card reflects the newest project date rather than an export timestamp.
- Settings model path text boxes are read-only and model initialization uses default configured paths.
- The factory-reset confirmation dialog does not yet delete stored database rows.
- The minimum-price binary-search solver exists in the calculator layer but is not yet wired into the profit calculator screen.
- Automated tests and private repository documentation are not yet written.

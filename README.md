# SellerAI Studio

A local-first Windows desktop studio built for Indian e-commerce sellers.
It brings offline AI product photography, everyday image editing, and marketplace shipping and profit calculators into one app.

## Key Features

- **Offline AI Product Photo Pipeline:** Generates product photo variations locally from a single product image using SDXL Base 1.0, ControlNet Canny conditioning, optional background removal, and optional 2x upscaling via Real-ESRGAN. Includes 6 style presets (White Background, Lifestyle, Gradient, Outdoor, Dark Luxury, and Flat Lay) and a batch variation count slider from 1 to 50.
- **Background Replacer:** Removes product backgrounds locally in a background thread, previews the cutout, lets sellers switch between preset tones (White, Cream, Pastel Blue, Pastel Pink) or pick a custom color, and saves either a transparent PNG or a composited image.
- **Badge, Frame, and Watermark Editor:** Adds solid, gradient, neon glow, or double borders with adjustable thickness and corner radius. Automatically calculates discount percentages from MRP and selling price, supports price, discount, and custom text badges in 4 shapes (Rounded Rectangle, Pill, Circle, Star) with drag-and-drop placement, and adds configurable text watermarks across 9 anchor positions.
- **Batch Image Resizer and Compressor:** Processes multiple selected images at once to custom or original dimensions using high-quality resampling, and iteratively lowers JPEG quality (from 95 down to 10 in steps of 5) to fit a target maximum file size in KB.
- **Shipping Cost Calculator:** Computes volumetric weight (length, width, and height divided by 5000) and billable weight for Prepaid or COD orders across 4 Indian couriers (Delhivery, BlueDart, Shiprocket, and DTDC), complete with a sorted rate comparison list and bar chart.
- **Profit and Margin Calculator:** Estimates marketplace commissions, fixed fees, GST on fees, optional GST-inclusive selling price deductions (5%, 12%, 18%, or 28%), net profit, and margin percentage across Amazon, Flipkart, Meesho, Shopify, and Direct sales. Includes a visual cost breakdown bar and cross-platform comparison view.
- **Dashboard and Project Gallery:** Shows project counts, local AI model readiness status, a recent projects list, and a 4-column gallery view for inspecting saved outputs and opening their folders in Windows Explorer.
- **Settings:** Manages appearance theme (Dark, Light, or System), default batch size, local model status and initialization controls, and workspace output paths stored in SQLite.

## Tech Stack

- **UI:** CustomTkinter, Tkinter (Canvas, dialogs, message boxes), Windows Explorer integration
- **AI / ML:** PyTorch, Torchvision, Hugging Face Diffusers, Transformers, Accelerate, Stable Diffusion XL Base 1.0, ControlNet Canny for SDXL, rembg (U2Net ONNX), Real-ESRGAN and BasicSR
- **Image Processing:** Pillow (PIL), OpenCV, NumPy, ControlNet Aux (Canny edge detection with OpenCV fallback)
- **Database:** SQLite (local embedded database)
- **Tools:** Python, Git and GitHub, Requests (for one-time offline model downloads)

## Architecture

SellerAI Studio runs entirely as a local desktop application with no web server or external cloud API. UI views stay responsive by offloading heavy AI inference, image processing, and preview generation to background worker threads and passing status updates back to the main window thread.

```mermaid
flowchart TD
    UI["Desktop UI Layer (Dashboard, AI Studio, Image Tools, Calculators, Settings)"]
    Services["Service Layer (Pipeline Orchestration and Background Jobs)"]
    AI["AI Modules (Background Removal, Prompt Builder, SDXL + ControlNet, Upscaler)"]
    Calc["Calculator Modules (Shipping Rates, Marketplace Fees, GST, Margins)"]
    DB["Local SQLite Database (Settings, Projects, Generated Images)"]
    FS["Local File Storage (Model Weights and Output Images)"]

    UI --> Services
    UI --> Calc
    UI --> DB
    Services --> AI
    Services --> DB
    Services --> FS
    AI --> FS
```

For a closer look at each layer and data flow, see [docs/architecture.md](docs/architecture.md).

## Main Workflow

The core AI product photography pipeline runs locally on CPU or CUDA GPU:

```mermaid
flowchart LR
    A["Upload Product Image"] --> B["Optional Background Removal (U2Net)"]
    B --> C["Canny Edge Extraction (ControlNet Aux or OpenCV)"]
    C --> D["Build Style Prompt and Negative Prompt"]
    D --> E["Generate Variations (SDXL + ControlNet Canny)"]
    E --> F["Optional 2x Upscaling (Real-ESRGAN)"]
    F --> G["Save Outputs and Record in SQLite"]
```

## Project Structure

High-level folder layout (folder names only; private source files are not included in this showcase):

- `ai/` — Local AI model wrappers for background removal, prompt templates, SDXL with ControlNet Canny generation, and Real-ESRGAN upscaling.
- `calculators/` — Pure business logic for Indian courier shipping rates, volumetric weight, marketplace fees, GST, and profit margin calculations.
- `database/` — Local SQLite connection, table creation, column migrations, and read/write helpers.
- `services/` — Orchestration layer connecting the desktop UI to AI pipelines, local files, and database records.
- `ui/` — CustomTkinter pages, collapsible sidebar navigation, image editing workspaces, calculator screens, and settings view.
- `logs/` — Runtime log directory (excluded from version control).
- `docs/` — Showcase architecture documentation.

## Application Views

A quick overview of the 9 desktop views pre-loaded in the CustomTkinter shell:

| View | Purpose | Key Highlights |
| --- | --- | --- |
| **Dashboard** | Workspace overview | Project counts, local AI model readiness status, and recent projects list |
| **AI Product Studio** | Local photo generation | Single-image input, 6 style presets, 1–50 batch slider, progress thread, elapsed timer, and cancel support |
| **Background Replacer** | Cutout and color swap | Threaded `rembg` removal, preset tones (White, Cream, Pastel Blue, Pastel Pink) or custom color, transparent PNG or composited save |
| **Badge, Frame & Watermark Editor** | Listing visuals | 4 border styles, auto-calculated discount badges, 4 badge shapes with drag-and-drop placement, and 9-anchor text watermarks |
| **Batch Resizer** | Bulk optimization | Multi-image Lanczos resizing and iterative JPEG quality reduction (95 to 10 in steps of 5) for target KB limits |
| **Shipping Calculator** | Courier comparison | Volumetric weight (`L × W × H / 5000`), Prepaid/COD modes, and ranked bar chart for Delhivery, BlueDart, Shiprocket, and DTDC |
| **Profit Calculator** | Margin analysis | Marketplace commissions, fixed fees, GST handling (5%, 12%, 18%, 28%), cost breakdown bar, and cross-platform comparison |
| **Project Gallery** | Output browsing | 4-column gallery view for inspecting saved outputs and opening folders in Windows Explorer |
| **Settings** | Local configuration | Theme (Dark, Light, System), default batch size, local model status/initialization, and SQLite-backed output paths |

## My Role

I designed and built SellerAI Studio as a solo project, covering the desktop interface, local AI pipeline integration, image editing tools, e-commerce calculators, and SQLite persistence.
Through this work, I gained practical experience running diffusion and upscaling models offline, handling library compatibility fallbacks between PyTorch, Diffusers, OpenCV, and BasicSR, keeping desktop UIs responsive with worker threads, and mapping interactive canvas coordinates to full-resolution image exports.
TODO: Add any personal background, timeline, or coursework/portfolio context you want to highlight.

## Status

- **Complete:** Desktop shell with collapsible sidebar navigation, offline model download helper, SDXL + ControlNet Canny generation wrapper with OpenCV fallback, `rembg` background removal, Real-ESRGAN upscaling wrapper with compatibility shim, 6 style prompt templates, background replacer UI, interactive badge/frame/watermark editor, batch image resizer and compressor, shipping cost calculator with comparison chart, profit and margin calculator with platform comparison, and SQLite settings storage.
- **In Progress:** Restoring/finalizing local file-handling and export service modules, linking generated images accurately to individual project IDs instead of a fixed default, displaying live generated-image totals on the dashboard, wiring the minimum selling price helper into the profit calculator UI, enabling real database clearing for factory reset, applying custom saved model paths during model loading, and adding project documentation and automated tests in the private repository.

---

Source code is private. Available for review on request.

## Contact

- **Email:** vandansutariya921@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/vandan-sutariya-32585a376/
- **GitHub (Showcase Repo):** https://github.com/Vandan0921/sellerai-studio-showcase

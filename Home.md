Rendered
# Tutorial: Vitrina

This project, "Vitrina," is an application that helps **automatically generate technical drawings** for *corner cabinet parts*. Users input dimensions and select product details through a **user interface**, which then uses *predefined rules* to create a detailed **SVG diagram**. The application can also *import data from Excel* to pre-fill the form and **export these drawings** as *PDF documents*, individually or in batches.


## Visual Overview

```mermaid
flowchart TD
    A0["User Interface & Input Management
"]
    A1["Product Configuration & Rules
"]
    A2["Technical Diagram Renderer (SVG)
"]
    A3["Excel Data Integration & Unit Lookup
"]
    A4["PDF Generation & Batch Export
"]
    A0 -- "Triggers rendering" --> A2
    A0 -- "Retrieves configurations" --> A1
    A0 -- "Loads Excel data" --> A3
    A3 -- "Populates form fields" --> A0
    A0 -- "Initiates PDF export" --> A4
    A1 -- "Provides drawing rules" --> A2
    A2 -- "Generates SVG content" --> A4
    A1 -- "Supplies branding logos" --> A4
```

## Chapters

1. [Technical Diagram Renderer (SVG)](1_Technical_Diagram_Renderer.md)
2. [Product Configuration & Rules](2_product_configuration_rules.md)
3. [User Interface & Input Management](3_user_interface_input_management.md)
4. [Excel Data Integration & Unit Lookup](4_excel_data_integration_unit_lookup.md)
5. [PDF Generation & Batch Export](5_pdf_generation_batch_export.md)
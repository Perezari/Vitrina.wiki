Welcome back! In [Chapter 1: Technical Diagram Renderer (SVG)](01_technical_diagram_renderer__svg__.md), we learned how Vitrina draws diagrams. In [Chapter 2: Product Configuration & Rules](02_product_configuration___rules_.md), we saw how it uses "recipe books" for different product styles. And in [Chapter 3: User Interface & Input Management](03_user_interface___input_management_.md), we explored how you interact with the system by typing values and selecting options.

But what if you have a huge project with dozens, or even hundreds, of unique cabinet doors? Imagine having to type the `width`, `height`, `material`, `glass type`, and `door side` for each one, one by one. This would be a massive, time-consuming task, and it would be very easy to make mistakes!

This is where "Excel Data Integration & Unit Lookup" comes to the rescue! It's like having a super-smart assistant that can read a big order list (your Excel file) and instantly fill out the forms for you.

## What Problem Does It Solve?

This system allows Vitrina to:

*   **Read Complex Data:** Understand all the details for many parts directly from an Excel spreadsheet.
*   **Identify Units:** Find each individual item (like a specific cabinet door) within that data.
*   **Pre-fill Forms Automatically:** Once you select an item, all its relevant details (width, height, material, etc.) are automatically put into the correct input fields on your screen.
*   **Streamline Workflow:** Speed up your work, especially for large projects, by removing the need for endless manual data entry.

In short, it turns a long, tedious process into a quick, automated one!

## How It Works: Your Smart Assistant for Excel

Let's look at a common example: you have an Excel file listing all the cabinet doors for a new kitchen project. Each row in your Excel file might represent a different "unit" or part, with its own width, height, material, and other specifications.

Here’s how Vitrina uses this system:

1.  **You Upload an Excel File:** You click a button, choose your Excel file, and Vitrina reads it.
2.  **Vitrina Reads the Data:** The system scans the file, understands the different columns, and collects all the information.
3.  **You Pick a "Unit" Number:** Instead of typing `width` and `height`, you now select a "Unit Number" from a dropdown list. This list is automatically created from your Excel file!
4.  **Form Fills Itself:** As soon as you select a unit, all the related fields on the screen (width, height, material, etc.) instantly fill up with the data from the Excel sheet.
5.  **Diagram Updates:** Just like before, the [Technical Diagram Renderer (SVG)](01_technical_diagram_renderer__svg__.md) then instantly updates the drawing based on the new, automatically filled data.

This means you can quickly jump between different units in your project without re-typing anything!

## Under the Hood: Reading Excel and Updating the Form

Let's see the sequence of events when you upload an Excel file and select a unit.

```mermaid
sequenceDiagram
    participant User
    participant HTML UI (index.html)
    participant main.js (Script)
    participant XLSX Library
    participant ProfileConfig (profiles.js)
    participant Renderer (SVG)

    User->>HTML UI (index.html): Clicks "Choose File"
    User->>HTML UI (index.html): Selects "project.xlsx"
    HTML UI (index.html)->>main.js (Script): "change" event for excelFile input
    main.js (Script)->>XLSX Library: Read Excel file data
    XLSX Library->>main.js (Script): Returns data as JavaScript objects
    main.js (Script)->>main.js (Script): Stores data (excelRows, unitsMeta)
    main.js (Script)->>HTML UI (index.html): Populates "Unit Number" dropdown
    User->>HTML UI (index.html): Selects "U001" from dropdown
    HTML UI (index.html)->>main.js (Script): "change" event for unitNum dropdown
    main.js (Script)->>main.js (Script): Calls searchUnit("U001")
    main.js (Script)->>main.js (Script): Finds "U001" data in excelRows
    main.js (Script)->>HTML UI (index.html): Fills form fields (Width, Height, etc.)
    main.js (Script)->>ProfileConfig (profiles.js): Gets product rules based on new material
    ProfileConfig (profiles.js)->>main.js (Script): Returns specific settings
    main.js (Script)->>Renderer (SVG): Instructs to draw with new data
    Renderer (SVG)->>HTML UI (index.html): Updates the SVG diagram
    HTML UI (index.html)->>User: Shows "U001" diagram with all details
```

### 1. The Excel File Input

First, your HTML page needs a way to select an Excel file:

```html
<!-- index.html (simplified) -->
<div class="file-upload">
    <label for="excelFile" class="file-label">בחר קובץ Excel</label>
    <input type="file" id="excelFile" accept=".xls,.xlsx">
    <span class="file-name">לא נבחר קובץ</span>
</div>
<div class="row">
    <div>
        <label for="unitNum">מספר יחידה</label>
        <input id="unitNum" type="text" placeholder="מספר יחידה">
    </div>
    <!-- ... other form fields ... -->
</div>
```

**Explanation:**
*   `excelFile`: This is the special input field that allows you to choose a file from your computer.
*   `unitNum`: Initially, this is a simple text input. But, as we'll see, Vitrina will cleverly change it into a dropdown menu once an Excel file is loaded!

### 2. Reading the Excel File (JavaScript)

When you choose an Excel file, a JavaScript "event listener" (like an ear, from [Chapter 3: User Interface & Input Management](03_user_interface___input_management_.md)) detects the change and triggers a function. This function uses a special library called `XLSX` to read the file.

```javascript
// main.js (simplified)

let excelRows = []; // This will hold all our Excel data

excelFile.addEventListener("change", function (e) {
    const file = e.target.files[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = function (e) {
        const data = new Uint8Array(e.target.result);
        const workbook = XLSX.read(data, { type: 'array' });

        // Convert the first sheet of the workbook into a list of JavaScript objects
        excelRows = XLSX.utils.sheet_to_json(workbook.Sheets[workbook.SheetNames[0]], { range: 6 });

        console.log("Example first row:", excelRows[0]);
        // Example output in console:
        // Example first row: { 'יחידה': 'U001', 'רוחב': 400, 'אורך': 1920, 'סוג החומר': 'G05_קואדרו', 'מלואה': 'BL-103' }

        // ... more logic to process and populate unitNum dropdown ...
    };
    reader.readAsArrayBuffer(file); // Reads the file
});
```

**Explanation:**
*   `excelRows = []`: This is where Vitrina will store all the data it reads from your Excel file. Each item in this list will be one row from your Excel sheet.
*   `XLSX.read(...)`: This is the powerful function that opens and understands your Excel file.
*   `XLSX.utils.sheet_to_json(...)`: This is the magic step! It takes the raw Excel sheet and turns it into a list of JavaScript objects (like dictionaries). Each object represents a row, and the keys are your column headers (e.g., `'יחידה'`, `'רוחב'`, `'אורך'`).
*   `{ range: 6 }`: This tells the system to start reading from row 6 in Excel, ignoring header rows if your actual data starts later.

### 3. Automatically Creating the Unit Dropdown

After reading the Excel file, Vitrina intelligently replaces the simple "Unit Number" text input with a dropdown menu, populated with all the unique unit numbers found in your file.

```javascript
// main.js (simplified, inside the excelFile.addEventListener function)

        // ... after excelRows is populated ...

        // Example data structure that might be created from excelRows
        // unitsMeta = {
        //   'U001': { doorSide: 'left', glass: 'BL-103' },
        //   'U002': { doorSide: 'right', glass: 'NO_ZIP' },
        //   // ... and so on ...
        // };

        // If 'unitNum' is still a text input, change it to a select dropdown
        if (unitNumInput.tagName.toLowerCase() === "input") {
            const select = document.createElement("select");
            select.id = "unitNum";

            const units = Object.keys(unitsMeta); // Get unique unit numbers
            units.forEach((unit, index) => {
                const option = document.createElement("option");
                option.value = unit;
                option.textContent = unit;
                select.appendChild(option);
                if (index === 0) select.value = unit; // Select the first unit by default
            });

            unitContainer.replaceChild(select, unitNumInput); // Swap input for select
            unitNumInput = select; // Update the reference
        }

        // Now, add an event listener to the *new* dropdown
        unitNumInput.addEventListener("change", function () {
            searchUnit(this.value); // When a unit is selected, call searchUnit
        });

        // If there's a selected unit, load its data immediately
        if (unitNumInput.value) {
            searchUnit(unitNumInput.value);
        }
```

**Explanation:**
*   `unitsMeta`: This is a helpful object that Vitrina builds to quickly look up key details (like `doorSide` or `glass`) for each unit number.
*   `document.createElement("select")`: This creates a new HTML dropdown menu.
*   `unitContainer.replaceChild(select, unitNumInput)`: This line literally takes the old text `input` field for `unitNum` and replaces it with the brand-new `select` (dropdown) field.
*   `unitNumInput.addEventListener("change", ...)`: Now that we have a dropdown, we attach an "ear" to it. Whenever you pick a different unit number, the `searchUnit()` function is called.

### 4. Looking Up and Filling the Form (`searchUnit` Function)

The `searchUnit()` function is the heart of this system. It takes the selected unit number, finds its data in `excelRows`, and then updates all the relevant form fields.

```javascript
// main.js (simplified)

function searchUnit(unitNum) {
    if (!excelRows.length || !unitNum) return;

    // Find the row in excelRows that matches the selected unitNum
    const row = excelRows.find(r => {
        const val = r['יחידה']; // 'יחידה' means 'Unit' in Hebrew
        return String(val).trim() === String(unitNum).trim();
    });

    if (!row) return; // If unit not found, stop

    // Auto-fill input fields with data from the Excel row
    frontW.value = row['רוחב'] || ''; // 'רוחב' means 'Width'
    cabH.value = row['אורך'] || '';   // 'אורך' means 'Length' or 'Height'

    let doorSide = '';
    // Determine door side based on 'שם החלק' (Part Name) in Excel
    if (row['שם החלק']) {
        const partName = row['שם החלק'];
        if (partName.includes('ימין')) doorSide = 'left'; // 'ימין' means 'Right'
        else if (partName.includes('שמאל')) doorSide = 'right'; // 'שמאל' means 'Left'
    }
    // If not found in row, check pre-calculated metadata
    if (!doorSide && unitsMeta[unitNum]?.doorSide) {
        doorSide = unitsMeta[unitNum].doorSide;
    }
    sideSelect.value = doorSide; // Set the door side dropdown

    // Handle material type and profile
    if (row['סוג החומר']) { // 'סוג החומר' means 'Material Type'
        const [color, type] = row['סוג החומר'].split('_'); // e.g., "G05_קואדרו"
        document.getElementById('profileColor').value = color || '';

        // Find the supplier based on the profile type (from Chapter 2 config)
        let foundSupplier = null;
        for (const supplier in ProfileConfig.SUPPLIERS_PROFILES_MAP) {
            if (ProfileConfig.SUPPLIERS_PROFILES_MAP[supplier].includes(type)) {
                foundSupplier = supplier;
                break;
            }
        }
        if (foundSupplier) {
            sapakSelect.value = foundSupplier;
            fillProfileOptions(); // Update profile options for the new supplier
        }
        profileSelect.value = type || ''; // Set the profile type dropdown
    }

    // Set glass model
    document.getElementById('glassModel').value = row['מלואה'] || ''; // 'מלואה' means 'Infill' or 'Glass'

    draw(); // VERY IMPORTANT: Redraw the SVG with all the new data!
}
```

**Explanation:**
*   `excelRows.find(...)`: This efficiently searches through all the rows we loaded from Excel to find the one that matches the `unitNum` you selected.
*   `frontW.value = row['רוחב']`: This is where the magic happens! It takes the `רוחב` (Width) value from the found Excel row and puts it directly into the `frontW` input field on your screen. It does the same for `cabH` (Height).
*   **Dynamic Supplier and Profile:** Based on the `סוג החומר` (Material Type) from Excel (e.g., "G05\_קואדרו"), it extracts the color ("G05") and the profile type ("קואדרו"). It then smartly figures out which `Sapak` (supplier) offers that `profileType` (using the `ProfileConfig.SUPPLIERS_PROFILES_MAP` from [Chapter 2: Product Configuration & Rules](02_product_configuration___rules_.md)), sets the supplier dropdown, and then fills the profile dropdown with the correct profile.
*   `draw()`: After all the fields are updated, it calls the `draw()` function (from [Chapter 1: Technical Diagram Renderer (SVG)](01_technical_diagram_renderer__svg__.md)) to instantly update the technical diagram on your screen with the new details.

This entire process happens in a blink, making it seem like Vitrina instantly knows everything about your chosen unit!

## Conclusion

The "Excel Data Integration & Unit Lookup" system is a huge leap in efficiency for Vitrina. It transforms manual data entry into an automated process, allowing you to load complex project data from an Excel file, quickly select individual units, and have all the relevant form fields automatically pre-filled. This saves an enormous amount of time, reduces errors, and ensures consistency across all your project parts.

This powerful feature also lays the groundwork for even more advanced capabilities, which we'll explore in the next chapter, where we'll learn how to generate multiple PDFs at once using this Excel data.

Next, we'll dive into [Chapter 5: PDF Generation & Batch Export](05_pdf_generation___batch_export_.md).
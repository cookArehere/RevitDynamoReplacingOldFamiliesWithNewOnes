# Revit Element Type Swapper with Parameter Preservation (Dynamo + Python)

This Dynamo script for Autodesk Revit automates mass element type swapping (e.g., structural framing, beams, columns, or walls) while ensuring 100% preservation of instance parameters (such as Mark, Comments, and custom shared parameters) without deleting elements or losing their unique Element IDs.

---

## 📌 Problem Statement & Solution

### ❌ The Standard Way (Create & Delete):
Most basic Dynamo scripts replicate the original element's location lines, generate a brand new element of the target type, and then delete the old one.
* **The Downsides:** This completely destroys the unique **Element ID (GUID)**, which breaks model tracking in coordination software like **Navisworks, BIM 360, or Procore**. It also wipes out hosted elements and causes beam join geometries to recalculate, often changing the actual lengths or positions.

###  The Advanced Way via Python API (This Script):
This script performs a direct type swap by accessing the element's internal type parameter (`BuiltInParameter.ELEM_TYPE_PARAM`) within a single, optimized transaction.
* **The Upsides:** The element **is never deleted**. Its ID, hosted details, and precise spatial coordinates remain intact. The Python node safely stores instance data in the system memory, updates the family type, and immediately writes the parameters back before Revit registers any data loss.

---

## 🛠️ Script Architecture

The workspace is highly efficient and clean, requiring only 4 distinct nodes:
1. **Selection (Source Elements):** `Family Types` ➡️ `All Elements of Family Type` (Selects the current beams/elements in the model).
2. **Target Type:** `Family Types` (Selects the new family type/cross-section to apply).
3. **Parameters List (Code Block):** A unified array containing the exact names of the parameters you want to migrate.
4. **Execution Center:** `Python Script` (Processes the selection. Inputs required: `IN[0]` = Elements, `IN[1]` = Target Type, `IN[2]` = Parameters Array).

---

## 🚀 How to Set Up and Run

### 1. Configure the Parameters Array (Code Block)
Double-click on your Dynamo canvas to create a **Code Block** and feed it into **`IN[2]`** of the Python node. List all the instance parameters you need to preserve inside curly brackets `{}` separated by commas. 
```text
{"Mark", "Comments", "Description", "Comments_Structural"};



Ensure your node graph routing follows this order exactly:

IN[0] ➡️ Connect to the Elements output of your All Elements of Family Type node.

IN[1] ➡️ Connect to the Family Type output of the Family Types node representing your new target type.

IN[2] ➡️ Connect to your Code Block listing the parameter names.

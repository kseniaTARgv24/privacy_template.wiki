# Privacy Policy Generator

## Overview
This script generates a **privacy policy** in both **JSON** and **HTML** formats based on user input. It collects company details and data usage information, then saves the results as files.

## How It Works
1. **User Input**:
   - Accepts cookie policy (not used further).
   - Asks for **company name** and **contact email** (validated for "@").
   - Collects **data collection type**, **usage**, and **storage duration**.
   
2. **Data Processing**:
   - Stores the collected data in a dictionary (`privacyData`).
   - Saves it as `privacy_template.json`.

3. **HTML Generation**:
   - Formats a privacy policy using an **HTML template**.
   - Saves it as `privacy_template.html`.

4. **Completion**:
   - Prints `"molodec"` when JSON is saved.
   - Prints `"done!"` after the HTML file is created.

## Usage
```sh
[python script](https://github.com/kseniaTARgv24/privacy_template/tree/master/PythonApplication1)


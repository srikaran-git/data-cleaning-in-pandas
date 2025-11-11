# 🧹 Data Cleaning in Pandas

This project demonstrates how to clean and preprocess customer call data using the **Pandas** library in Python.  
It focuses on removing unnecessary columns, handling missing values, cleaning text data, and formatting phone numbers — common tasks in real-world data preparation.

---

## 📁 Project Structure


---

## 🧠 Key Cleaning Steps

1. **Remove Duplicates** – Ensures each record is unique.  
2. **Drop Unnecessary Columns** – Removes the `Not_Useful_Column`.  
3. **Clean String Columns** –  
   - Removes unwanted symbols like `/`, `.`, `_` from `Last_Name`.  
   - Replaces inconsistent values like `N/a`, `Na--` with blank or `NaN`.  
4. **Format Phone Numbers** –  
   - Removes special characters (`-`, `/`, `|`).  
   - Converts them into a consistent format: `XXX-XXX-XXXX`.  
5. **Split Address Field** –  
   - Extracts `Address`, `City`, and `State/Zip` from a single string column.  
6. **Standardize Boolean Fields** – Converts “Yes/No” to “Y/N” for `Paying Customer` and `Do_Not_Contact`.  
7. **Remove Invalid Records** –  
   - Drops customers marked “Do Not Contact”.  
   - Removes entries with missing phone numbers.  
8. **Reset Index** – Ensures a clean, continuous index after row removals.

---

## 🛠️ Requirements

- Python 3.x  
- Pandas  
- (Optional) Jupyter Notebook or Google Colab  

Install dependencies:
```bash
pip install pandas

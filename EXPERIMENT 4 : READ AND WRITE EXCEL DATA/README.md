# EXPERIMENT 4: READ AND WRITE EXCEL DATA

## NAME: Hema Priya S

## REG NO: 212225240051

## AIM:

To read data from an Excel file and write the retrieved data into another Excel file using UiPath Workbook activities.

## SOFTWARE REQUIRED:

- UiPath Studio
- Windows Operating System
- WPS Office

## ALGORITHM:

### Step 1:
Create a new UiPath project named `ExcelReadWrite`.

### Step 2:
Create a folder named `ExcelData` and prepare an Excel file named `InputData.xlsx` containing sample data with Name, Age, and City columns.

### Step 3:
Open UiPath Studio and create a Sequence in the Main workflow.

### Step 4:
Add the Read Range (Workbook) activity to read data from the input Excel file.

### Step 5:
Set the workbook path, sheet name, and range. Store the retrieved data in a DataTable variable named `dtData`.

### Step 6:
Add the Write Range (Workbook) activity below the Read Range activity.

### Step 7:
Set the output workbook path as `OutputData.xlsx`, specify the sheet name and starting cell, and provide `dtData` as the input.

### Step 8:
Save and run the workflow to transfer the data from the input Excel file to the output Excel file.

## PROCEDURE:

1. Open UiPath Studio and create a new project named `ExcelReadWrite`.
2. Create a folder named `C:\RPA\ExcelData`.
3. Create an Excel file named `InputData.xlsx` with the following sample data:

| Name | Age | City |
|---|---:|---|
| Hema | 20 | Chennai |
| Menaka | 20 | Thiruthani |

4. Open the Main workflow and add a Sequence activity.
5. Search for and add the Read Range (Workbook) activity.
6. Configure the input workbook path, sheet name, and range.
7. Create a DataTable variable named `dtData` to store the retrieved data.
8. Add the Write Range (Workbook) activity below the Read Range activity.
9. Configure the output workbook path as `C:\RPA\ExcelData\OutputData.xlsx`.
10. Set the sheet name as `ExcelOutput`, starting cell as `A1`, and provide `dtData` as the input.
11. Save and execute the workflow.
12. Open `OutputData.xlsx` and verify that the input data has been successfully written.

## WORKFLOW:

```text
          START
            |
            v
     Create InputData.xlsx
            |
            v
       Read Range
       (Workbook)
            |
            v
     Store Data in dtData
            |
            v
       Write Range
       (Workbook)
            |
            v
      Create OutputData.xlsx
            |
            v
       Verify Output
            |
            v
           END
```

## OUTPUT SCREENSHOTS:

### 1. Input Excel Data




<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/29e94263-568f-4bfd-bc23-f59c62554724" />


### 2. Complete UiPath Workflow

<img width="388" height="516" alt="image" src="https://github.com/user-attachments/assets/6714101d-297d-476d-bd7c-16f4353af4bd" />

### 3. Output Excel Data

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/d052408e-6fd3-42dc-ac06-4f6f5f0c2752" />



## RESULT:

Thus, the Excel data was successfully read from `InputData.xlsx` using the Read Range (Workbook) activity and written into `OutputData.xlsx` using the Write Range (Workbook) activity in UiPath.

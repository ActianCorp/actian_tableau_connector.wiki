## Tableau TDVT Quick Setup

Concise steps for installing, configuring, and running the Tableau TDVT test suite on Windows 10.

Reference to Tableau TDVT setup instructions: https://tableau.github.io/connector-plugin-sdk/docs/tdvt

These steps have been verified to work with:  
- ODBC connector **actian_odbc.taco** (Manifest-Version: 1.0)  
- JDBC connector **actian_jdbc.taco** (Manifest-Version: 1.0)  
- Tableau Desktop 2022.2  
- Actian Ingres 11.2  

Assumptions:
  - The git client is installed locally on Windows
  - Tableau Desktop is installed

## Steps

Note the distinction between the "base" directory and the "workspace" directory.
The workspace directory needs to be a subdirectory of the base directory.


1. Create a base directory and change to this directory.

2. Create and activate a python virtual environment  
```
    python -m venv .venv  
    .venv\Scripts\activate.bat  
```

(Optional) Update pip version:  `python -m pip install --upgrade pip`

3. Clone the connector-plugin-sdk.
```
   git clone https://github.com/tableau/connector-plugin-sdk.git
```

4. Change to directory `connector-plugin-sdk/tdvt`

**_TODO: Replace steps 5 and 6 with instead doing setup with `-e`_**

5. Create archive package (ignore "Error while finding module specification...")
```
    python -m setup.py sdist --formats gztar
```

6. Change to the `dist` directory and install the test suite.
```
    python -m pip install tdvt-2.7.0.tar.gz
```

7. Verify the tdvt package is installed
```
python -m pip list
```

8. Ensure tdvt database data is loaded from:  

    https://github.com/clach04/connector-plugin-sdk/tree/actian/tests/datasets/TestV1/actian
    Reference to original: https://github.com/tableau/connector-plugin-sdk/tree/master/tests/datasets/TestV1

**_TODO: Move test data into this Actian connector repo_**

9. Return to the base directory and create a workspace directory (use any unique name).

10. Change into the workspace directory and run remaining commands from the workspace directory.

11. Set up TDVT workspace with empty environment.   
```
     python -m tdvt.tdvt action --setup
```

12. Set the path to **tabquerytool** in `<workspace directory>/config/tdvt/tdvt_override.ini`  
    _Do not use quotes in the ini file for the path to tabquerytool.exe_  
    e.g.  
```
    TAB_CLI_EXE_X64 = C:\Program Files\Tableau\Tableau 2022.2\bin\tabquerytool.exe
```

13. Start Tableau Desktop and follow [connector_plugin-sdk](https://tableau.github.io/connector-plugin-sdk/docs/tdvt) instructions under section "Test a new data source".  
     a. Save tds files to `<workspace>/tds` directory.  
     b. Use data source file names: `cast_calcs.<dsname>.tds`, `Staples.<dsname>.tds`  

14. Run the TDVT `generate` command from workspace directory to update config files.
```
     python -m tdvt.tdvt run <dsname> --generate
```

15. Add the data source.  
     Set password now (or optionally later)  
     Skip logical config for now. Dealt with in next step.    

```
     python -m tdvt.tdvt action --add_ds <dsname>
```

16. Edit `config/<dsname>.ini` file and add the logical config to use (if one not chosen already).
```
     # Example

     LogicalQueryFormat = mhabiger_Camel

     [LogicalConfig]
     Name = mhabiger_Camel
     tablename = $dsName
     tablePrefix = [mhabiger].
```

#### Reminder: Tests must be generated and run from the workspace directory

17. Re-Generate tests
```
     python -m tdvt.tdvt run <dsname> --generate
```

18. List tests
```
     python -m tdvt.tdvt list <dsname>
```

19. Run smoke tests
```
     python -m tdvt.tdvt run <dsname> --verify 
```

20. Run full test suite
```
     python -m tdvt.tdvt run <dsname>
```

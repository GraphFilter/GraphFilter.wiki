# Virtual Environment

Inside the project directory, create a virtual environment (venv)

At the ```cmd```, at the project's root directory, type:

```bash
python -m venv .\venv
```

After that you should see a venv directory.

To use the virtual environment, run:

```bash
.\venv\bin\activate
```

# Building
To build the project, PyInstaller will be required. You can use it directly from the virtual environment.

## Creating spec file

To create the spec file, run the following command:


```bash
pyi-makespec --icon .\resources\icons\hexagon.ico --windowed --add-data ".\resources\data;resources\data" --add-data ".\resources\icons;resources\icons" --name GraphFilter --onefile app.py
```

This will create an ```GraphFilter.spec``` file.

## Run PyInstaller
After creating the spec file, run the following command:

```bash
pyinstaller GraphFilter.spec
```

And then you will see that two folders were created inside the project structure: `build` and `dist`.  
Inside `dist` will be an executable file that runs the program.

# Running

To run the program you just need to double click the executable.
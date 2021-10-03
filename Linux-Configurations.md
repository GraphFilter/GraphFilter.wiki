# Virtual Environment

Inside the project directory, create a virtual environment (venv)

At the ```cmd```, at the project's root directory, type:

```bash
python -m venv .\venv
```

After that you should see a venv directory.

To use the virtual environment, run:

```bash
source ./venv/bin/activate
```

> The terminal will show you that you are inside the virtual environment somehow, usually with a flag (venv) above the insert line. 

# Building
To build the project, PyInstaller will be required. You can use it directly from the virtual environment.

## Create spec file

To create the spec file, run the following command:

```bash
pyi-makespec --icon ./resources/icons/hexagon.ico --windowed --add-data "./resources/data:resources/data" --add-data "./resources/icons:resources/icons" --name GraphFilter --onefile app.py
```

This will create an ```GraphFilter.spec``` file.

> Create a spec file it's useful because it's easier to change some configuration in the file instead of the command line, since it has too many options.

## Run PyInstaller
After creating the spec file, run the following command:

```bash
pyinstaller GraphFilter.spec
```

And then you will see that two folders were created inside the project structure: `build` and `dist`.  
Inside `dist` will be an executable file that runs the program.

# Compacting

Compact the `GraphFilter` file inside `dist` genereted by PyInstaller.

```bash
tar -czvf GraphFilter-2.0.0-linux.tar.gz /dist/GraphFilter
```

# Executing

Use the following command to extract the file:

```bash
tar -xzvf GraphFilter-2.0.0-linux.tar.gz
```

To run the program you just need to run:

```bash
./GraphFilter
```

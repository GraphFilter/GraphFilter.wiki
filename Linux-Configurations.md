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
> ⚠️ Linux have some problem to collect packages, in this case, PulP. That said, generating the build without an spec file is not possible.
```bash
pyinstaller --icon ./resources/icons/hexagon.png --add-data "./resources/data:resources/data" --add-data "./resources/icons:resources/icons" --collect-data pulp --onefile --clean --noconfirm --noconsole --name GraphFilter-x.x.x-linux app.py
```

## Create spec file
> Create a spec file it's useful because it's easier to change some configuration in the file instead of the command line, since it has too many options.

Alternatively, it is possible to create the spec file, which is just replace `pyinstaller` for `pyi-makespec`, removing the `--clean` and `--noconfirm` options. 

```bash
pyi-makespec --icon ./resources/icons/hexagon.png --add-data "./resources/data:resources/data" --add-data "./resources/icons:resources/icons" --collect-data pulp  --onefile --noconsole --name GraphFilter-x.x.x-linux app.py
```

This will create an ```GraphFilter-x.x.x-linux.spec``` file.
> Replace x.x.x for the version number of the release

## Issue
Because of an issue with PyInstaller, it's necessary to add the following to the spec file, right after the creation and definition of the `a` variable:

```spec
def get_pulp_path():
    import pulp
    return pulp.__path__[0]

a.datas += Tree(get_pulp_path(), prefix='pulp', excludes=["*.pyc"])
```


After creating and modifying the spec file, run the following command:

```bash
pyinstaller GraphFilter-x.x.x-linux.spec
```

And then you will see that two folders were created inside the project structure: `build` and `dist`.  
Inside `dist` will be an executable file that runs the program.

# Executing

To run the program, from the folder you downloaded the executable, you just need to run:

```bash
./GraphFilter
```

or double click the file.

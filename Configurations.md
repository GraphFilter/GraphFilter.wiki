## Setup

To run and edit the project, be sure to have installed in your computer the following software:

- [Python](https://www.python.org/downloads/)
- [Pip](https://pip.pypa.io/en/stable/installing/)
- A code editor
- [Git](https://git-scm.com/downloads) (optional)

## Cloning

To clone this repo using git, using the terminal, go to a folder where you want the project to be and run:

```
git clone https://github.com/GraphFilter/GraphFilter.git
```

## Downloading

You can download the source code from a [release](https://github.com/GraphFilter/GraphFilter/releases).

## Virtual Environment

A virtual environment is a place where you can add and modify libraries installations separated from your local Python. Using a virtual environment helps to maintain the applications isolated, since each application utilizes its own version of a library and has different packages as well.

Inside the project directory, [create a virtual environment](https://docs.python.org/3/library/venv.html) (venv)

At the ```cmd```, type:

```
python -m venv ./venv
```

After that you should see a venv directory.

To run commands using venv, navigate to find the `activate` file:
#### Windows:
```
GraphFilter
│   ...
│   app.py
│   ...
└─── venv
     └─── Scripts
         │   activate
```

#### Linux:
```
GraphFilter
│   ...
│   app.py
│   ...
└─── venv
     └─── bin
         │   activate
```
To use the virtual environment, run:
```
./activate
```
The terminal will show you that you are inside the virtual environment somehow, usually with a flag (venv) above the insert line.  

## Required libraries

Preferably using the virtual environment, install the project requirements:

```
pip install -r requirements.txt
```

You can also install the libraries using your local python. However, the virtual environment will prevent you to install the libs in the local computer, and it will be available only on the project scope, avoiding conflicting versions of the libs. But you have to remember to always activate the virtual environment before running or editing.

## Adding Libraries

To install a new library, inside the virtual environment, run the command:
```
pip install your-library
```
Whenever you install a new library, you need to update the ```requirements.txt``` file.

At the ```cmd```, run:
```
pip freeze > requirements.txt
```

## Running

To see the project running, inside the virtual environment at ```cmd```, run:
```
python app.py
```

## Building
To build the project, PyInstaller will be required. You can use it directly from the virtual environment.

### Simpleeval modification

Simpleeval has a problem when building that throws an error because there is a method missing in the source code. To solve this, navigate to the `simpleeval.py` file:

#### Windows
```
venv/Lib/site-packages/simpleeval.py
```

#### Linux
```
venv/lib/python3.8/site-packages/simpleeval.py
```
> The python version may be different than 3.8

And above the line that declares `DISALLOW_FUNCTIONS`, add the empty `help` method:
 
```python
def help():
  pass

DISALLOW_FUNCTIONS = { .... }
```
> This solves the problem, but it's not a good practice. An [issue was opened](https://github.com/danthedeckie/simpleeval/issues/88) in the GitHub's simpleeval to inform them about the problem.


### Create a spec file
The spec file tells PyInstaller how to build the project, setting up some configurations.  
There is a command that creates a file with a template based on the options we give:  
- ``` -i [path]  ``` : add a icon to the executable file that its in the given path
- ``` -w  ``` : create a windowned application without showing the console

To create the spec file, run the following command:
```
pyi-makespec -i resources/icons/hexagon.ico -w app.py
```
This will create an ```app.spec``` file.

### Add files to spec
The program needs some files in a determinate path that cannot be bundled, and we need to add them in the spec file.  

Inside the ```app.spec``` file, declare a variable to map the files required, and set `datas` inside `a` to reference this variable:

```spec
added_files = [
         ( 'resources/data', './resources/data' ),
         ( 'resources/icons', './resources/icons' )
         ]
a = Analysis(['app.py'],
             ...
             datas=added_files,

```

### Change executable name

In the same ```app.spec``` file, change the name of the outputted executable file:

```spec
exe = EXE(pyz,
          ...
          name='GraphFilter',
```

### Change exported name folder
In the ```app.spec```, change the name of the resulting folder:

```spec
coll = COLLECT(exe,
               ...
               name='GraphFilter')
```
### Run PyInstaller
After configuring the spec file, run the following command:

```
pyinstaller app.spec
```
And then you will see that two folders were created inside the project structure: `build` and `dist`.  
Inside `dist` will be an executable file that runs the program.

## Installing


## Linux

### Step 1:
From a terminal, go to the location where you downloaded the file:
```bash
cd path/to/download
```
### Step 2:
Extract the following command to extract the file:

```bash
tar -xzvf GraphFilterLinux.tar.gz
```
This will extract to the same folder you placed the original file.  
If you want to change directory, run:

```bash
tar -xzvf GraphFilterLinux.tar.gz -C /path/to/another/directory
```

### Step 3:
Enter the extracted GraphFilter directory:
```bash
cd GraphFilter
```

### Step 4:
Launch the program
```bash
./GraphFilter
```


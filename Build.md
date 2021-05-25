- add 
def help():
  pass
on simpleeval source code 

- pyi-makespec -i resources/icons/hexagon.ico -w app.py
  - i: icon
  - w: windowned without console

- add files to spec
added_files = [
         ( 'resources/data', './resources/data' ),
         ( 'resources/icons', './resources/icons' )
         ]

a = Analysis(['app.py'],
             ...
             datas=added_files,

- change executable name
exe = EXE(pyz,
          ...
          name='GraphFilter',

- pyinstaller app.spec
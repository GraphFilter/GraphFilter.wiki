- add on simpleeval source code 
```python
def help():
  pass
```
- create spec file
```
pyi-makespec -i resources/icons/hexagon.ico -w app.py
```
> i: icon  
> w: windowned without console

- add files to spec

```spec
added_files = [
         ( 'resources/data', './resources/data' ),
         ( 'resources/icons', './resources/icons' )
         ]
a = Analysis(['app.py'],
             ...
             datas=added_files,

```

- change executable name

```spec
exe = EXE(pyz,
          ...
          name='GraphFilter',
```
- run
```
pyinstaller app.spec
```
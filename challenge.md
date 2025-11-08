# FastAPI feature challenge - HTTP logging in interactive docs page

The loosely defined goal for this challenge is to modify the repo so the interactive docs web UI can display the raw HTTP request and response text that is literally received and sent on every request.

This will require figuring some things out:
- How to run the code from source. Probably we should import it into another module.
- where is the interactive docs UI code
- What is the full path from request to response 
- Can we even see the raw http req and resp? Does that require starlette? 
- ...

## Notes

What is the structure of the repo ?

Lessons learned:
- How modules and packages work in python? 
- module and package are both "module" object suprisingly
- `__init__.py` will run whenever the corresponding package is imported (by directory name)
- packages which do not have `__init__.py` create "namespace" packages and behave differently

#### How does import resolution work then? 
We have variants 
- import [mod | package]
- from package import mod
- from [package.]mod import [function | class | var]

The theory here is that import "thing" or from "thing" import ..., thing is always an object 
with properties that can be evaluated in the import statement. 

Question: Where does it end? Can we do `from class import property on class` ? 
Answer: We cannot. You can dot dereference as far as you like on nested package/module. 
python does not support doing this on other class types. However you can absolutely 
just import your class and dot reference from there as usual. So there's a world where this 
could make sense. Probably just a design decision -- and likely a good one. 

Now.

# How does path resolution work? 
we do `import thing`. Where does the name thing need to be? 

Resolution occurs in this order:
1. check sys.modules - looks through already imported modules <- This seems key to stale/cached modules 
2. check sys.path - directory containing executing script, std library, site packages, anything manually appended

About sys.path:
At each directory path in sys.path, python attempts to resolve files with extensions in this order
1. `thing.so` / thing.pyd
2. `thing.py` <- module
3. `thing/__init__.py` <- package












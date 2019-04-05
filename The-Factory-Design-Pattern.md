All factories appear to be defined in [application_factory.py](https://github.com/BRAINSia/NiftyNet/blob/dev/niftynet/engine/application_factory.py).    

This project adheres to the static factory method pattern.      
[helpful stack overflow](https://stackoverflow.com/questions/929021/what-are-static-factory-methods)     
    
## The Factory Hierarchy
All factories extend the base class of `ModuleFactory` [src code](https://github.com/BRAINSia/NiftyNet/blob/8daa23b3b9f3029a309cc0a15a339ff3f6643727/niftynet/engine/application_factory.py#L283)    
```python
class ModuleFactory(object):
    """
    General interface for importing a class by its name.
    """
    SUPPORTED = None
    type_str = 'object'

    @classmethod
    def create(cls, name):
        """
        import a class by name
        """
        return select_module(name, cls.type_str, cls.SUPPORTED)
```

Open this uml png in a new tab for a closer look:
![uml diagram](./imgs/application_factory_uml.png)


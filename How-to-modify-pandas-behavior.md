Objective:
modify the pandas library slightly either by overriding methods and accessors for more convenient ones, or by adding new ones.
Ideally possibility, one would have the possibility to select one mode, or another. 

### Monkey patching ?
Advantages? Drawbacks?

#### Partial 
Advantages?
Change easily default parameters
Drawbacks?
Might not change the right functions or attribute if not applied to the correct object, or after some imports (cache issues?).  


https://medium.com/@bubbapora_76246/cleaner-python-code-with-partials-fef04d347390

#### pandas_flavor
Advantages?  
Created for this type of task  
Drawbacks?  
might not be able to overide existing methods.

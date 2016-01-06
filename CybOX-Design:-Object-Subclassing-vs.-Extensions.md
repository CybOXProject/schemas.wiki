### Issue Description

As currently designed, CybOX makes extensive use of subclassing in defining its various Objects, as outlined in the diagram below. Here, each arrow (-->) originating from an Object and going to another indicates that the Object at the end of the arrow is a subclass of its parent.

![CybOX Object Subclasses](http://cyboxproject.github.io/cybox3.0/cybox_object_subclassing.png)

There are two main issues that exist around this implementation: 

* Excessive sub-classing. Objects such as the Windows Driver are three levels deep in their respective class hierarchy, which means that changes to any of their parents cascade to their "leaf" Objects. Accordingly, this makes maintenance and versioning difficult, as it means that the version of any "leaf" Objects needs to be updated in conjunction with their parents.
* Inconsistent class-based design. Currently, CybOX is inconsistent with the way it uses sub-classing in its Objects. For instance, there are cases (such as with the Windows Thread Object) where a parent Object should be defined (i.e., a Thread Object) to serve as the base class and yet is not. Conversely, there are cases where a parent Object is defined only to serve as a base class and is unlikely to be ever used by itself, such as with the GUI Object.


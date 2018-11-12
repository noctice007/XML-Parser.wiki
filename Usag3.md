### Dealing with Sub-Parents
what if the your xml has a sub-parent within one of its parents like
***

![](https://github.com/bond0O7/XML-Parser/blob/master/examples%20images/subs.png)

then you should use **setSubParent(const string& parent)** method in **XMLParser**
in our case we use **xp.setSubParent("live")**
and when we want to get the data from it we use **subParent()** which returns a pointer to the current sub-parent

and if the current sub-parent also has a sub-parent you then have to type:
**xp.subParent()->setSubParent(const string& parent)**

and so on



![](https://github.com/bond0O7/XML-Parser/blob/master/examples%20images/code_sub-parent.png)


***

**Note1:** all the applicable rules in the parents tag can be applied withing sub-parent as shown 
***

**Note2:** you must consider the resolution scope like the example bellow:
***


**xp.setParent("parent");**

**cout << xp.getString("city");** // that's alright

//but

**xp.setSubParent("live");**

**cout << xp.getString("name");** //error, cannot see 'name' tag

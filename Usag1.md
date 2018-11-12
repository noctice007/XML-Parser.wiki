First of all to use the library you must and always copy-paste the folder XML_Parser to your project(where you put it depends on your project of course)
so let's move on

second:
you simply include xmlparser.hpp on to use the library

**# Note:**
The whole library is within **XML** namespace

you can only use one class to perform the parsing,
the class is **XMLParser** that is found in **XML** namespace

the XMLParser's user is prompted to use only one constructor and it's 
**XMLParser(const string& parent, const string& fileName, bool support_attrib=false)**
where

***

**parent:** the parent tag you want to parse
***

**fileName:** the xml file name(doesn't matter the extension) what is important is the content from my point of view
***

**support_attrib:** to specify whether the parent tag support attributes or not
***

**support_attrib** is set to **false** by default
***


no matter how, the best way to explain something is by examples of course
So we have a file called test.xml

it contains:
![](https://github.com/bond0O7/XML-Parser/blob/master/examples%20images/test_xml_file.png)

                                              ### Common Methods

the available methods are:

***

for extracting information:

**string getString(const string& tag)**

**int getInt(const string& tag)**

**long getLong(const string& tag)**

**double getDouble(const string& tag)**

**float getFloat(const string& tag)**

**bool getBool(const string& tag)**

**char getChar(const string& tag)**

where:

**tag:** the name of the tag that has information.

***


for configuration:

***

**void setParent(const string& parent);**
***


**parent:** the name of the new parent.

For iteration through the parent with the same name:

**bool next():** to the next parent

**bool prev():** to the previous parent

***



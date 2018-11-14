                                       ### dealing with sub-parent

***
you only use this method:

**XMLParser*** **subParent(const string& sub_parent_name)**

it returns a pointer to the current sub-parent

**Note:** if you have sub-sub-parent you only need to type
`xp.subParent("sub_parent")->subParent("sub_sub_parent")->getInt("tag_name");`

and so on
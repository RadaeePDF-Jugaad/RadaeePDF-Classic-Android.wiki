---
title: com.radaee.pdf.adv.Obj
summary: Created by radaee on 2015/3/30. 

---

# com.radaee.pdf.adv.Obj



Created by radaee on 2015/3/30. 

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Obj](com.radaee.pdf.adv.Obj#function-obj)**(long handle) |
| long | **[get_hand](com.radaee.pdf.adv.Obj#function-get-hand)**() |
| final int | **[DictGetItemCount](com.radaee.pdf.adv.Obj#function-dictgetitemcount)**()<br>get item count of dictionary or stream obj  |
| final String | **[DictGetItemTag](com.radaee.pdf.adv.Obj#function-dictgetitemtag)**(int index)<br>get item name of dictionary or stream by index  |
| final [Obj](com.radaee.pdf.adv.Obj#function-obj) | **[DictGetItem](com.radaee.pdf.adv.Obj#function-dictgetitem)**(int index)<br>get item of dictionary or stream by index  |
| final [Obj](com.radaee.pdf.adv.Obj#function-obj) | **[DictGetItem](com.radaee.pdf.adv.Obj#function-dictgetitem)**(String tag)<br>get item of dictionary or stream by tag  |
| final void | **[DictSetItem](com.radaee.pdf.adv.Obj#function-dictsetitem)**(String tag)<br>set empty object to item by tag.  |
| final void | **[DictRemoveItem](com.radaee.pdf.adv.Obj#function-dictremoveitem)**(String tag)<br>remove item by tag  |
| final int | **[ArrayGetItemCount](com.radaee.pdf.adv.Obj#function-arraygetitemcount)**()<br>get item count of array  |
| final [Obj](com.radaee.pdf.adv.Obj#function-obj) | **[ArrayGetItem](com.radaee.pdf.adv.Obj#function-arraygetitem)**(int index)<br>get item of array by index.  |
| final void | **[ArrayAppendItem](com.radaee.pdf.adv.Obj#function-arrayappenditem)**()<br>add an empty object to tail of array.  |
| final void | **[ArrayInsertItem](com.radaee.pdf.adv.Obj#function-arrayinsertitem)**(int index)<br>insert an empty object to array by position.  |
| final void | **[ArrayRemoveItem](com.radaee.pdf.adv.Obj#function-arrayremoveitem)**(int index)<br>remove an item from array  |
| final void | **[ArrayClear](com.radaee.pdf.adv.Obj#function-arrayclear)**()<br>remove all items from array.  |
| final boolean | **[GetBoolean](com.radaee.pdf.adv.Obj#function-getboolean)**()<br>get boolean value from object.  |
| final void | **[SetBoolean](com.radaee.pdf.adv.Obj#function-setboolean)**(boolean v)<br>set boolean value to object, and set object type to boolean.  |
| final int | **[GetInt](com.radaee.pdf.adv.Obj#function-getint)**()<br>get int value from object.  |
| final void | **[SetInt](com.radaee.pdf.adv.Obj#function-setint)**(int v)<br>set int value to object, and set object type to int.  |
| final float | **[GetReal](com.radaee.pdf.adv.Obj#function-getreal)**()<br>get float value from object.  |
| final void | **[SetReal](com.radaee.pdf.adv.Obj#function-setreal)**(float v)<br>set float value to object, and set object type to float.  |
| final String | **[GetName](com.radaee.pdf.adv.Obj#function-getname)**()<br>get name value from object.  |
| final void | **[SetName](com.radaee.pdf.adv.Obj#function-setname)**(String v)<br>set name value to object, and set object type to name.  |
| final String | **[GetAsciiString](com.radaee.pdf.adv.Obj#function-getasciistring)**()<br>get string value from object.  |
| final String | **[GetTextString](com.radaee.pdf.adv.Obj#function-gettextstring)**()<br>get string value from object.  |
| final byte[] | **[GetHexString](com.radaee.pdf.adv.Obj#function-gethexstring)**()<br>get string value from object.  |
| final void | **[SetAsciiString](com.radaee.pdf.adv.Obj#function-setasciistring)**(String v)<br>set ascii string value to object, and set object type to string.  |
| final void | **[SetTextString](com.radaee.pdf.adv.Obj#function-settextstring)**(String v)<br>set unicode string value to object, and set object type to string.  |
| final void | **[SetHexString](com.radaee.pdf.adv.Obj#function-sethexstring)**(byte[] v)<br>set binary string value to object, and set object type to string.  |
| final [Ref](com.radaee.pdf.adv.Ref) | **[GetReference](com.radaee.pdf.adv.Obj#function-getreference)**()<br>get cross reference from object.  |
| final void | **[SetReference](com.radaee.pdf.adv.Obj#function-setreference)**([Ref](com.radaee.pdf.adv.Ref) v)<br>set cross reference to object, and set object type to reference.  |
| final void | **[SetDict](com.radaee.pdf.adv.Obj#function-setdict)**()<br>set object type to dictionary.  |
| final void | **[SetArray](com.radaee.pdf.adv.Obj#function-setarray)**()<br>set object type to array.  |
| final int | **[GetType](com.radaee.pdf.adv.Obj#function-gettype)**()<br>get type of object  |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.adv.Obj#variable-hand)**  |

## Public Functions Documentation

### function Obj

```java
public Obj(
    long handle
)
```


### function get_hand

```java
public long get_hand()
```


### function DictGetItemCount

```java
public final int DictGetItemCount()
```

get item count of dictionary or stream obj 

**Return**: count. 

### function DictGetItemTag

```java
public final String DictGetItemTag(
    int index
)
```

get item name of dictionary or stream by index 

**Parameters**: 

  * **index** 0 based index value. 


**Return**: tag of item. 

### function DictGetItem

```java
public final Obj DictGetItem(
    int index
)
```

get item of dictionary or stream by index 

**Parameters**: 

  * **index** o based index value. 


**Return**: PDF object data. 

### function DictGetItem

```java
public final Obj DictGetItem(
    String tag
)
```

get item of dictionary or stream by tag 

**Parameters**: 

  * **tag** tag.same as DictSetItem 


**Return**: PDF object data. 

### function DictSetItem

```java
public final void DictSetItem(
    String tag
)
```

set empty object to item by tag. 

**Parameters**: 

  * **tag** tag same as DictGetItem 




 u can use DictGetItem(key) to get object, after DictSetItem. 


### function DictRemoveItem

```java
public final void DictRemoveItem(
    String tag
)
```

remove item by tag 

**Parameters**: 

  * **tag** tag of item 


### function ArrayGetItemCount

```java
public final int ArrayGetItemCount()
```

get item count of array 

**Return**: count. 

### function ArrayGetItem

```java
public final Obj ArrayGetItem(
    int index
)
```

get item of array by index. 

**Parameters**: 

  * **index** 0 based index. 


**Return**: PDF object data. 

### function ArrayAppendItem

```java
public final void ArrayAppendItem()
```

add an empty object to tail of array. 



 u can use ArrayGetItem([ArrayGetItemCount()](com.radaee.pdf.adv.Obj#function-arraygetitemcount) - 1) to get Object after [ArrayAppendItem()](com.radaee.pdf.adv.Obj#function-arrayappenditem)


### function ArrayInsertItem

```java
public final void ArrayInsertItem(
    int index
)
```

insert an empty object to array by position. 

**Parameters**: 

  * **index** 0 based index 




 u can use ArrayGetItem(index) to get Object after [ArrayInsertItem()](com.radaee.pdf.adv.Obj#function-arrayinsertitem)


### function ArrayRemoveItem

```java
public final void ArrayRemoveItem(
    int index
)
```

remove an item from array 

**Parameters**: 

  * **index** 0 based index. 


### function ArrayClear

```java
public final void ArrayClear()
```

remove all items from array. 

### function GetBoolean

```java
public final boolean GetBoolean()
```

get boolean value from object. 

**Return**: boolean value. 

### function SetBoolean

```java
public final void SetBoolean(
    boolean v
)
```

set boolean value to object, and set object type to boolean. 

**Parameters**: 

  * **v** boolean value 


### function GetInt

```java
public final int GetInt()
```

get int value from object. 

**Return**: int value. 

### function SetInt

```java
public final void SetInt(
    int v
)
```

set int value to object, and set object type to int. 

**Parameters**: 

  * **v** int value 


### function GetReal

```java
public final float GetReal()
```

get float value from object. 

**Return**: float value. 

### function SetReal

```java
public final void SetReal(
    float v
)
```

set float value to object, and set object type to float. 

**Parameters**: 

  * **v** float value 


### function GetName

```java
public final String GetName()
```

get name value from object. 

**Return**: name value. 

### function SetName

```java
public final void SetName(
    String v
)
```

set name value to object, and set object type to name. 

**Parameters**: 

  * **v** name value 


### function GetAsciiString

```java
public final String GetAsciiString()
```

get string value from object. 

**Return**: ascii string value. 

### function GetTextString

```java
public final String GetTextString()
```

get string value from object. 

**Return**: Unicode string value. 

### function GetHexString

```java
public final byte[] GetHexString()
```

get string value from object. 

**Return**: binary string value. 

### function SetAsciiString

```java
public final void SetAsciiString(
    String v
)
```

set ascii string value to object, and set object type to string. 

**Parameters**: 

  * **v** ascii string value 


### function SetTextString

```java
public final void SetTextString(
    String v
)
```

set unicode string value to object, and set object type to string. 

**Parameters**: 

  * **v** unicode string value 


### function SetHexString

```java
public final void SetHexString(
    byte[] v
)
```

set binary string value to object, and set object type to string. 

**Parameters**: 

  * **v** binary string value 


### function GetReference

```java
public final Ref GetReference()
```

get cross reference from object. 

**Return**: cross reference item. 

### function SetReference

```java
public final void SetReference(
    Ref v
)
```

set cross reference to object, and set object type to reference. 

**Parameters**: 

  * **v** cross reference 


### function SetDict

```java
public final void SetDict()
```

set object type to dictionary. 

and empty dictionary data created. 


### function SetArray

```java
public final void SetArray()
```

set object type to array. 

and empty array created. 


### function GetType

```java
public final int GetType()
```

get type of object 

**Return**: object type as following: null = 0,

 boolean = 1,

 int = 2,

 real = 3,

 string = 4,

 name = 5,

 array = 6,

 dictionary = 7,

 reference = 8,

 stream = 9,

 others unknown., 

## Protected Attributes Documentation

### variable hand

```java
long hand;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
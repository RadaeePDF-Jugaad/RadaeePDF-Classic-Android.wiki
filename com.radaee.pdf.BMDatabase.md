---
title: com.radaee.pdf.BMDatabase
summary: class for PDF Book-mark database. 

---

# com.radaee.pdf.BMDatabase



class for PDF Book-mark database.  [More...](#detailed-description)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| boolean | **[OpenOrCreate](com.radaee.pdf.BMDatabase#function-openorcreate)**(String db_path)<br>open exist database file or create it if not exist.  |
| void | **[Close](com.radaee.pdf.BMDatabase#function-close)**()<br>close database  |
| long | **[RecOpen](com.radaee.pdf.BMDatabase#function-recopen)**(String look_path)<br>Get a RecordSet handle, by input PDF file path.  |
| void | **[RecClose](com.radaee.pdf.BMDatabase#function-recclose)**(long rec)<br>Close a RecordSet handle.  |
| int | **[RecGetCount](com.radaee.pdf.BMDatabase#function-recgetcount)**(long rec)<br>Get items count of RecordSet.  |
| String | **[RecItemGetName](com.radaee.pdf.BMDatabase#function-recitemgetname)**(long rec, int index)<br>Get item name by index.  |
| int | **[RecItemGetPage](com.radaee.pdf.BMDatabase#function-recitemgetpage)**(long rec, int index)<br>Get page no by index.  |
| boolean | **[RecItemRemove](com.radaee.pdf.BMDatabase#function-recitemremove)**(long rec, int index)<br>remove item by index.  |
| boolean | **[RecItemInsert](com.radaee.pdf.BMDatabase#function-reciteminsert)**(long rec, String name, int pageno)<br>insert item.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.pdf.BMDatabase#function-finalize)**() |

## Detailed Description

```java
public class com.radaee.pdf.BMDatabase;
```

class for PDF Book-mark database. 

**Author**: Radaee 

**Version**: 1.1 
## Public Functions Documentation

### function OpenOrCreate

```java
public boolean OpenOrCreate(
    String db_path
)
```

open exist database file or create it if not exist. 

**Parameters**: 

  * **db_path** DB path 


**Return**: true or false 

(Database for BookMark) 


### function Close

```java
public void Close()
```

close database 

### function RecOpen

```java
public long RecOpen(
    String look_path
)
```

Get a RecordSet handle, by input PDF file path. 

**Parameters**: 

  * **look_path** PDF path to lookup. 


**Return**: handle value of RecordSet. 

### function RecClose

```java
public void RecClose(
    long rec
)
```

Close a RecordSet handle. 

**Parameters**: 

  * **rec** handle value of RecordSet. obtained by RecOpen 


### function RecGetCount

```java
public int RecGetCount(
    long rec
)
```

Get items count of RecordSet. 

**Parameters**: 

  * **rec** RecordSet Handle, obtained by RecOpen 


**Return**: records count 

### function RecItemGetName

```java
public String RecItemGetName(
    long rec,
    int index
)
```

Get item name by index. 

**Parameters**: 

  * **rec** RecordSet Handle that returned by RecOpen 
  * **index** 0 based index value, range:[0, [RecGetCount()](com.radaee.pdf.BMDatabase#function-recgetcount)-1] 


**Return**: name of item. 

### function RecItemGetPage

```java
public int RecItemGetPage(
    long rec,
    int index
)
```

Get page no by index. 

**Parameters**: 

  * **rec** RecordSet Handle that returned by RecOpen 
  * **index** 0 based index value, range:[0, [RecGetCount()](com.radaee.pdf.BMDatabase#function-recgetcount)-1] 


**Return**: 0 based page NO. 

### function RecItemRemove

```java
public boolean RecItemRemove(
    long rec,
    int index
)
```

remove item by index. 

**Parameters**: 

  * **rec** RecordSet Handle that returned by RecOpen 
  * **index** 0 based index value, range:[0, [RecGetCount()](com.radaee.pdf.BMDatabase#function-recgetcount)-1] 


**Return**: true or false. 

### function RecItemInsert

```java
public boolean RecItemInsert(
    long rec,
    String name,
    int pageno
)
```

insert item. 

**Parameters**: 

  * **rec** RecordSet Handle that returned by RecOpen 
  * **name** label of BookMark. 
  * **pageno** 0 based page no recorded. 


**Return**: true or false 

## Protected Functions Documentation

### function finalize

```java
protected void finalize()
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
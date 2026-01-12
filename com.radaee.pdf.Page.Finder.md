---
title: com.radaee.pdf.Page.Finder

---

# com.radaee.pdf.Page.Finder





## Public Functions

|                | Name           |
| -------------- | -------------- |
| final int | **[GetCount](com.radaee.pdf.Page.Finder#function-getcount)**()<br>get find count in this page.  |
| final int | **[GetFirstChar](com.radaee.pdf.Page.Finder#function-getfirstchar)**(int index)<br>get first char index.  |
| final int | **[GetEndChar](com.radaee.pdf.Page.Finder#function-getendchar)**(int index) |
| final void | **[Close](com.radaee.pdf.Page.Finder#function-close)**()<br>free memory of find session.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.pdf.Page.Finder#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.Page.Finder#variable-hand)**  |

## Public Functions Documentation

### function GetCount

```java
public final int GetCount()
```

get find count in this page. 

**Return**: count or 0 if no found. 

### function GetFirstChar

```java
public final int GetFirstChar(
    int index
)
```

get first char index. 

**Parameters**: 

  * **index** 0 based index value. range:[0, FindGetCount()-1] 


**Return**: the first char index of texts, see: ObjsGetString. range:[0, [ObjsGetCharCount()](com.radaee.pdf.Page#function-objsgetcharcount)-1] 

### function GetEndChar

```java
public final int GetEndChar(
    int index
)
```


### function Close

```java
public final void Close()
```

free memory of find session. 

## Protected Functions Documentation

### function finalize

```java
protected void finalize()
```


## Protected Attributes Documentation

### variable hand

```java
long hand;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
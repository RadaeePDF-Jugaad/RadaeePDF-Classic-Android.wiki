---
title: com.radaee.pdf.Document.Outline

---

# com.radaee.pdf.Document.Outline





## Public Functions

|                | Name           |
| -------------- | -------------- |
| String | **[GetTitle](com.radaee.pdf.Document.Outline#function-gettitle)**()<br>get label of [Outline](com.radaee.pdf.Document.Outline) |
| boolean | **[SetTitle](com.radaee.pdf.Document.Outline#function-settitle)**(String title)<br>set label of [Outline](com.radaee.pdf.Document.Outline).  |
| [Outline](com.radaee.pdf.Document.Outline) | **[GetNext](com.radaee.pdf.Document.Outline#function-getnext)**()<br>get next  |
| [Outline](com.radaee.pdf.Document.Outline) | **[GetChild](com.radaee.pdf.Document.Outline#function-getchild)**()<br>get first child  |
| int | **[GetDest](com.radaee.pdf.Document.Outline#function-getdest)**()<br>get jumping page NO.  |
| int[] | **[GetDestFull](com.radaee.pdf.Document.Outline#function-getdestfull)**()<br>get jumping page NO.  |
| String | **[GetURI](com.radaee.pdf.Document.Outline#function-geturi)**()<br>get url string of [Outline](com.radaee.pdf.Document.Outline) |
| String | **[GetFileLink](com.radaee.pdf.Document.Outline#function-getfilelink)**()<br>get file link path of [Outline](com.radaee.pdf.Document.Outline) |
| boolean | **[AddNext](com.radaee.pdf.Document.Outline#function-addnext)**(String label, int pageno, float top)<br>insert outline after of this [Outline](com.radaee.pdf.Document.Outline).  |
| boolean | **[AddChild](com.radaee.pdf.Document.Outline#function-addchild)**(String label, int pageno, float top)<br>insert outline as first child of this [Outline](com.radaee.pdf.Document.Outline).  |
| boolean | **[RemoveFromDoc](com.radaee.pdf.Document.Outline#function-removefromdoc)**()<br>remove this [Outline](com.radaee.pdf.Document.Outline), and all children of this [Outline](com.radaee.pdf.Document.Outline).  |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.Document.Outline#variable-hand)**  |

## Public Functions Documentation

### function GetTitle

```java
public String GetTitle()
```

get label of [Outline](com.radaee.pdf.Document.Outline)

**Return**: title string 

### function SetTitle

```java
public boolean SetTitle(
    String title
)
```

set label of [Outline](com.radaee.pdf.Document.Outline). 

**Parameters**: 

  * **title** title to set 


**Return**: true or false. 



 a premium license is required for this method. 


### function GetNext

```java
public Outline GetNext()
```

get next 

**Return**: 

### function GetChild

```java
public Outline GetChild()
```

get first child 

**Return**: 

### function GetDest

```java
public int GetDest()
```

get jumping page NO. 

**Return**: 0 based page NO. 

### function GetDestFull

```java
public int[] GetDestFull()
```

get jumping page NO. 

**Return**: array of parameters.

 arr[0]: page NO to jump

 arr[1]: fit mode:

 0: only pageno

 1: [page /XYZ left top zoom]

 2: [page /Fit]

 3: [page /FitH top]

 4: [page /FitV left]

 5: [page /FitR left bottom right top]

 6: [page /FitB]

 7: [page /FitBH top]

 8: [page /FitBV left]

 arr[2]: left * 256

 arr[3]: top * 256

 arr[4]: right * 256

 arr[5]: bottom * 256

 arr[6]: zoom value 

and all other parameters. 


### function GetURI

```java
public String GetURI()
```

get url string of [Outline](com.radaee.pdf.Document.Outline)

**Return**: url string or null. 

### function GetFileLink

```java
public String GetFileLink()
```

get file link path of [Outline](com.radaee.pdf.Document.Outline)

**Return**: file link path string or null. 

### function AddNext

```java
public boolean AddNext(
    String label,
    int pageno,
    float top
)
```

insert outline after of this [Outline](com.radaee.pdf.Document.Outline). 

**Parameters**: 

  * **label** label of new outline. 
  * **pageno** 0 based page NO. 
  * **top** y in PDF coordinate. 


**Return**: true of false. 



 a premium license is required for this method. 


### function AddChild

```java
public boolean AddChild(
    String label,
    int pageno,
    float top
)
```

insert outline as first child of this [Outline](com.radaee.pdf.Document.Outline). 

**Parameters**: 

  * **label** label of new outline. 
  * **pageno** 0 based page NO. 
  * **top** y in PDF coordinate. 


**Return**: true or false. 



 a premium license is required for this method. 


### function RemoveFromDoc

```java
public boolean RemoveFromDoc()
```

remove this [Outline](com.radaee.pdf.Document.Outline), and all children of this [Outline](com.radaee.pdf.Document.Outline). 

**Return**: true or false. 



 this method connect previous [Outline](com.radaee.pdf.Document.Outline) and next [Outline](com.radaee.pdf.Document.Outline).

 a premium license is required for this method. 


## Protected Attributes Documentation

### variable hand

```java
long hand;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
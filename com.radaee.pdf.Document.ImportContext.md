---
title: com.radaee.pdf.Document.ImportContext

---

# com.radaee.pdf.Document.ImportContext





## Public Functions

|                | Name           |
| -------------- | -------------- |
| boolean | **[ImportPage](com.radaee.pdf.Document.ImportContext#function-importpage)**(int srcno, int dstno)<br>import a page to the document.  |
| void | **[Destroy](com.radaee.pdf.Document.ImportContext#function-destroy)**()<br>Destroy context object and free memory used.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[ImportContext](com.radaee.pdf.Document.ImportContext#function-importcontext)**([Document](com.radaee.pdf.Document#function-document) doc, long value) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.Document.ImportContext#variable-hand)**  |
| [Document](com.radaee.pdf.Document#function-document) | **[m_doc](com.radaee.pdf.Document.ImportContext#variable-m-doc)**  |

## Public Functions Documentation

### function ImportPage

```java
public boolean ImportPage(
    int srcno,
    int dstno
)
```

import a page to the document. 

**Parameters**: 

  * **srcno** 0 based page NO. from source [Document](com.radaee.pdf.Document) that passed to ImportStart. 
  * **dstno** 0 based page NO. to insert in this document object. 


**Return**: true or false. 



 a premium license is required for this method.

 do not forget to invoke [ImportContext.Destroy()](com.radaee.pdf.Document.ImportContext#function-destroy) after all pages are imported. 


### function Destroy

```java
public void Destroy()
```

Destroy context object and free memory used. 

## Protected Functions Documentation

### function ImportContext

```java
protected ImportContext(
    Document doc,
    long value
)
```


## Protected Attributes Documentation

### variable hand

```java
long hand;
```


### variable m_doc

```java
Document m_doc;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
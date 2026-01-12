---
title: com.radaee.pdf.Document.DocForm

---

# com.radaee.pdf.Document.DocForm





## Public Functions

|                | Name           |
| -------------- | -------------- |
| [ResFont](com.radaee.pdf.ResFont) | **[AddResFont](com.radaee.pdf.Document.DocForm#function-addresfont)**([Document.DocFont](com.radaee.pdf.Document.DocFont) dfont)<br>add font as resource of form.  |
| [ResImage](com.radaee.pdf.ResImage) | **[AddResImage](com.radaee.pdf.Document.DocForm#function-addresimage)**([Document.DocImage](com.radaee.pdf.Document.DocImage) dimg)<br>add image as resource of form.  |
| [ResGState](com.radaee.pdf.ResGState) | **[AddResGState](com.radaee.pdf.Document.DocForm#function-addresgstate)**([Document.DocGState](com.radaee.pdf.Document.DocGState) dgs)<br>add Graphic State as resource of form.  |
| [ResForm](com.radaee.pdf.ResForm) | **[AddResForm](com.radaee.pdf.Document.DocForm#function-addresform)**([DocForm](com.radaee.pdf.Document.DocForm) dform)<br>add sub-form as resource of form.  |
| void | **[SetContent](com.radaee.pdf.Document.DocForm#function-setcontent)**([PageContent](com.radaee.pdf.PageContent) content, float x, float y, float w, float h)<br>set content of form, need a box defined in form.  |
| void | **[SetTransparency](com.radaee.pdf.Document.DocForm#function-settransparency)**(boolean isolate, boolean knockout)<br>set this form as transparency.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.pdf.Document.DocForm#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [Document](com.radaee.pdf.Document#function-document) | **[m_doc](com.radaee.pdf.Document.DocForm#variable-m-doc)**  |
| long | **[hand](com.radaee.pdf.Document.DocForm#variable-hand)**  |

## Public Functions Documentation

### function AddResFont

```java
public ResFont AddResFont(
    Document.DocFont dfont
)
```

add font as resource of form. 

**Parameters**: 

  * **dfont** returned by [Document.NewFontCID()](com.radaee.pdf.Document#function-newfontcid)


**Return**: resource handle 

### function AddResImage

```java
public ResImage AddResImage(
    Document.DocImage dimg
)
```

add image as resource of form. 

**Parameters**: 

  * **dimg** returned by Document.NewImageXXX() 


**Return**: resource handle 

### function AddResGState

```java
public ResGState AddResGState(
    Document.DocGState dgs
)
```

add Graphic State as resource of form. 

**Parameters**: 

  * **dgs** returned by [Document.NewGState()](com.radaee.pdf.Document#function-newgstate)


**Return**: resource handle 

### function AddResForm

```java
public ResForm AddResForm(
    DocForm dform
)
```

add sub-form as resource of form. 

**Parameters**: 

  * **dform** returned by [Document.NewForm()](com.radaee.pdf.Document#function-newform)


**Return**: resource handle 

### function SetContent

```java
public void SetContent(
    PageContent content,
    float x,
    float y,
    float w,
    float h
)
```

set content of form, need a box defined in form. 

**Parameters**: 

  * **content** [PageContent](com.radaee.pdf.PageContent) object. 
  * **x** x of form's box 
  * **y** y of form's box 
  * **w** width of form's box 
  * **h** height of form's box 




 the box define edge of form area, which [PageContent](com.radaee.pdf.PageContent) object includes. 


### function SetTransparency

```java
public void SetTransparency(
    boolean isolate,
    boolean knockout
)
```

set this form as transparency. 

**Parameters**: 

  * **isolate** set to isolate, mostly are false. 
  * **knockout** set to knockout, mostly are false. 


## Protected Functions Documentation

### function finalize

```java
protected void finalize()
```


## Protected Attributes Documentation

### variable m_doc

```java
Document m_doc;
```


### variable hand

```java
long hand;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
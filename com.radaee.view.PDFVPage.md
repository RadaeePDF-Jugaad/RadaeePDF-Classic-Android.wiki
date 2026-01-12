---
title: com.radaee.view.PDFVPage

---

# com.radaee.view.PDFVPage





## Public Functions

|                | Name           |
| -------------- | -------------- |
| final boolean | **[IsFinished](com.radaee.view.PDFVPage#function-isfinished)**() |
| int | **[RenderPrepare](com.radaee.view.PDFVPage#function-renderprepare)**() |
| void | **[Draw](com.radaee.view.PDFVPage#function-draw)**([BMP](com.radaee.pdf.BMP) bmp, int scrollx, int scrolly)<br>draw to Bitmap, mostly it invoked by UI thread.  |
| final float | **[ToPDFX](com.radaee.view.PDFVPage#function-topdfx)**(float x, float scrollx)<br>map x position in view to PDF coordinate  |
| final float | **[ToPDFY](com.radaee.view.PDFVPage#function-topdfy)**(float y, float scrolly)<br>map y position in view to PDF coordinate  |
| final float | **[ToDIBX](com.radaee.view.PDFVPage#function-todibx)**(float x)<br>map x to [DIB](com.radaee.pdf.DIB) coordinate  |
| final float | **[ToDIBY](com.radaee.view.PDFVPage#function-todiby)**(float y)<br>map y to [DIB](com.radaee.pdf.DIB) coordinate  |
| final [Page](com.radaee.pdf.Page) | **[GetPage](com.radaee.view.PDFVPage#function-getpage)**()<br>get [Page](com.radaee.pdf.Page) object  |
| final int | **[GetPageNo](com.radaee.view.PDFVPage#function-getpageno)**()<br>get 0 based page NO.  |
| final int | **[GetX](com.radaee.view.PDFVPage#function-getx)**()<br>get x position in whole View  |
| final int | **[GetY](com.radaee.view.PDFVPage#function-gety)**()<br>get y position in whole View  |
| final float | **[GetScale](com.radaee.view.PDFVPage#function-getscale)**() |
| final int | **[GetVX](com.radaee.view.PDFVPage#function-getvx)**(float scrollx)<br>get x position in View  |
| final int | **[GetVY](com.radaee.view.PDFVPage#function-getvy)**(float scrolly)<br>get y position in View  |
| final int | **[GetWidth](com.radaee.view.PDFVPage#function-getwidth)**()<br>get page width in view  |
| final int | **[GetHeight](com.radaee.view.PDFVPage#function-getheight)**()<br>get page width in view  |
| final [Matrix](com.radaee.pdf.Matrix) | **[CreateMatrix](com.radaee.view.PDFVPage#function-creatematrix)**()<br>create a [Matrix](com.radaee.pdf.Matrix) object maps PDF coordinate to [DIB](com.radaee.pdf.DIB) coordinate.  |
| final [Matrix](com.radaee.pdf.Matrix) | **[CreateInvertMatrix](com.radaee.view.PDFVPage#function-createinvertmatrix)**(float scrollx, float scrolly)<br>create an Inverted [Matrix](com.radaee.pdf.Matrix) maps screen coordinate to PDF coordinate.  |
| final float | **[ToPDFSize](com.radaee.view.PDFVPage#function-topdfsize)**(float val)<br>convert size to PDF size  |
| Bitmap | **[Reflow](com.radaee.view.PDFVPage#function-reflow)**(int w, float scale, boolean render_images) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFVPage](com.radaee.view.PDFVPage#function-pdfvpage)**([Document](com.radaee.pdf.Document) doc, int pageno) |
| boolean | **[SetRect](com.radaee.view.PDFVPage#function-setrect)**(int x, int y, float scale) |
| [PDFVCache](com.radaee.view.PDFVCache) | **[CancelRender](com.radaee.view.PDFVPage#function-cancelrender)**()<br>cancel render session, mostly it invoked by UI thread.  |
| final void | **[SetSel](com.radaee.view.PDFVPage#function-setsel)**(float x1, float y1, float x2, float y2, int scrollx, int scrolly) |
| final boolean | **[SetSelMarkup](com.radaee.view.PDFVPage#function-setselmarkup)**(int type) |
| final String | **[GetSel](com.radaee.view.PDFVPage#function-getsel)**() |
| final void | **[ClearSel](com.radaee.view.PDFVPage#function-clearsel)**() |
| void | **[DrawDIB](com.radaee.view.PDFVPage#function-drawdib)**([DIB](com.radaee.pdf.DIB) dib, int scrollx, int scrolly) |
| final int[] | **[GetSelRect1](com.radaee.view.PDFVPage#function-getselrect1)**(int scrollx, int scrolly) |
| final int[] | **[GetSelRect2](com.radaee.view.PDFVPage#function-getselrect2)**(int scrollx, int scrolly) |
| void | **[Draw](com.radaee.view.PDFVPage#function-draw)**(Canvas canvas, int scrollx, int scrolly)<br>draw to Canvas, mostly it invoked by UI thread.  |
| final void | **[DeleteBmp](com.radaee.view.PDFVPage#function-deletebmp)**() |
| void | **[CreateBmp](com.radaee.view.PDFVPage#function-createbmp)**(Config bmp_format) |
| boolean | **[NeedBmp](com.radaee.view.PDFVPage#function-needbmp)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [PDFVCache](com.radaee.view.PDFVCache) | **[m_cache](com.radaee.view.PDFVPage#variable-m-cache)**  |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [Document](com.radaee.pdf.Document) | **[m_doc](com.radaee.view.PDFVPage#variable-m-doc)**  |
| [PDFVSel](com.radaee.view.PDFVSel) | **[m_sel](com.radaee.view.PDFVPage#variable-m-sel)**  |
| int | **[m_pageno](com.radaee.view.PDFVPage#variable-m-pageno)**  |
| float | **[m_scale](com.radaee.view.PDFVPage#variable-m-scale)**  |
| int | **[m_w](com.radaee.view.PDFVPage#variable-m-w)**  |
| int | **[m_h](com.radaee.view.PDFVPage#variable-m-h)**  |
| int | **[m_x](com.radaee.view.PDFVPage#variable-m-x)**  |
| int | **[m_y](com.radaee.view.PDFVPage#variable-m-y)**  |
| Bitmap | **[m_bmp](com.radaee.view.PDFVPage#variable-m-bmp)**  |

## Public Functions Documentation

### function IsFinished

```java
public final boolean IsFinished()
```


### function RenderPrepare

```java
public int RenderPrepare()
```


### function Draw

```java
public void Draw(
    BMP bmp,
    int scrollx,
    int scrolly
)
```

draw to Bitmap, mostly it invoked by UI thread. 

**Parameters**: 

  * **bmp** 
  * **scrollx** 
  * **scrolly** 


### function ToPDFX

```java
public final float ToPDFX(
    float x,
    float scrollx
)
```

map x position in view to PDF coordinate 

**Parameters**: 

  * **x** x position in view 
  * **scrollx** x scroll position 


**Return**: 

### function ToPDFY

```java
public final float ToPDFY(
    float y,
    float scrolly
)
```

map y position in view to PDF coordinate 

**Parameters**: 

  * **y** y position in view 
  * **scrolly** y scroll position 


**Return**: 

### function ToDIBX

```java
public final float ToDIBX(
    float x
)
```

map x to [DIB](com.radaee.pdf.DIB) coordinate 

**Parameters**: 

  * **x** x position in PDF coordinate 


**Return**: 

### function ToDIBY

```java
public final float ToDIBY(
    float y
)
```

map y to [DIB](com.radaee.pdf.DIB) coordinate 

**Parameters**: 

  * **y** y position in PDF coordinate 


**Return**: 

### function GetPage

```java
public final Page GetPage()
```

get [Page](com.radaee.pdf.Page) object 

**Return**: 

### function GetPageNo

```java
public final int GetPageNo()
```

get 0 based page NO. 

**Return**: 

### function GetX

```java
public final int GetX()
```

get x position in whole View 

**Return**: 

### function GetY

```java
public final int GetY()
```

get y position in whole View 

**Return**: 

### function GetScale

```java
public final float GetScale()
```


### function GetVX

```java
public final int GetVX(
    float scrollx
)
```

get x position in View 

**Parameters**: 

  * **scrollx** x scroll position 


**Return**: 

### function GetVY

```java
public final int GetVY(
    float scrolly
)
```

get y position in View 

**Parameters**: 

  * **scrolly** y scroll position 


**Return**: 

### function GetWidth

```java
public final int GetWidth()
```

get page width in view 

**Return**: 

### function GetHeight

```java
public final int GetHeight()
```

get page width in view 

**Return**: 

### function CreateMatrix

```java
public final Matrix CreateMatrix()
```

create a [Matrix](com.radaee.pdf.Matrix) object maps PDF coordinate to [DIB](com.radaee.pdf.DIB) coordinate. 

**Return**: 

### function CreateInvertMatrix

```java
public final Matrix CreateInvertMatrix(
    float scrollx,
    float scrolly
)
```

create an Inverted [Matrix](com.radaee.pdf.Matrix) maps screen coordinate to PDF coordinate. 

**Parameters**: 

  * **scrollx** current x for [PDFView](com.radaee.view.PDFView)
  * **scrolly** current y for [PDFView](com.radaee.view.PDFView)


**Return**: 

### function ToPDFSize

```java
public final float ToPDFSize(
    float val
)
```

convert size to PDF size 

**Parameters**: 

  * **val** size value, mostly are line width. 


**Return**: size value in PDF coordinate 

### function Reflow

```java
public Bitmap Reflow(
    int w,
    float scale,
    boolean render_images
)
```


## Protected Functions Documentation

### function PDFVPage

```java
protected PDFVPage(
    Document doc,
    int pageno
)
```


### function SetRect

```java
protected boolean SetRect(
    int x,
    int y,
    float scale
)
```


### function CancelRender

```java
protected PDFVCache CancelRender()
```

cancel render session, mostly it invoked by UI thread. 

**Return**: 

### function SetSel

```java
protected final void SetSel(
    float x1,
    float y1,
    float x2,
    float y2,
    int scrollx,
    int scrolly
)
```


### function SetSelMarkup

```java
protected final boolean SetSelMarkup(
    int type
)
```


### function GetSel

```java
protected final String GetSel()
```


### function ClearSel

```java
protected final void ClearSel()
```


### function DrawDIB

```java
protected void DrawDIB(
    DIB dib,
    int scrollx,
    int scrolly
)
```


### function GetSelRect1

```java
protected final int[] GetSelRect1(
    int scrollx,
    int scrolly
)
```


### function GetSelRect2

```java
protected final int[] GetSelRect2(
    int scrollx,
    int scrolly
)
```


### function Draw

```java
protected void Draw(
    Canvas canvas,
    int scrollx,
    int scrolly
)
```

draw to Canvas, mostly it invoked by UI thread. 

**Parameters**: 

  * **canvas** 


### function DeleteBmp

```java
protected final void DeleteBmp()
```


### function CreateBmp

```java
protected void CreateBmp(
    Config bmp_format
)
```


### function NeedBmp

```java
protected boolean NeedBmp()
```


## Public Attributes Documentation

### variable m_cache

```java
PDFVCache m_cache;
```


## Protected Attributes Documentation

### variable m_doc

```java
Document m_doc;
```


### variable m_sel

```java
PDFVSel m_sel;
```


### variable m_pageno

```java
int m_pageno;
```


### variable m_scale

```java
float m_scale;
```


### variable m_w

```java
int m_w = 0;
```


### variable m_h

```java
int m_h = 0;
```


### variable m_x

```java
int m_x;
```


### variable m_y

```java
int m_y;
```


### variable m_bmp

```java
Bitmap m_bmp = null;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
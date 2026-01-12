---
title: com.radaee.reader.PDFGLViewAct

---

# com.radaee.reader.PDFGLViewAct





Inherits from Activity, [com.radaee.view.ILayoutView.PDFLayoutListener](com.radaee.view.ILayoutView.PDFLayoutListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[onCreate](com.radaee.reader.PDFGLViewAct#function-oncreate)**(Bundle savedInstanceState) |
| void | **[onResume](com.radaee.reader.PDFGLViewAct#function-onresume)**() |
| void | **[onSaveInstanceState](com.radaee.reader.PDFGLViewAct#function-onsaveinstancestate)**(Bundle savedInstanceState) |
| void | **[onRestoreInstanceState](com.radaee.reader.PDFGLViewAct#function-onrestoreinstancestate)**(Bundle savedInstanceState) |
| void | **[onBackPressed](com.radaee.reader.PDFGLViewAct#function-onbackpressed)**() |
| void | **[OnPDFPageModified](com.radaee.reader.PDFGLViewAct#function-onpdfpagemodified)**(int pageno)<br>call when page changed.  |
| void | **[OnPDFPageChanged](com.radaee.reader.PDFGLViewAct#function-onpdfpagechanged)**(int pageno)<br>call when page scrolling.  |
| void | **[OnPDFAnnotTapped](com.radaee.reader.PDFGLViewAct#function-onpdfannottapped)**(int pno, [Annotation](com.radaee.pdf.Page.Annotation) annot)<br>call when annotation tapped.  |
| void | **[OnPDFBlankTapped](com.radaee.reader.PDFGLViewAct#function-onpdfblanktapped)**(int pagebo)<br>call when blank tapped on page, this mean not annotation tapped.  |
| void | **[OnPDFSelectEnd](com.radaee.reader.PDFGLViewAct#function-onpdfselectend)**(String text)<br>call select status end.  |
| void | **[OnPDFOpenURI](com.radaee.reader.PDFGLViewAct#function-onpdfopenuri)**(String uri) |
| void | **[OnPDFOpenJS](com.radaee.reader.PDFGLViewAct#function-onpdfopenjs)**(String js) |
| void | **[OnPDFOpenMovie](com.radaee.reader.PDFGLViewAct#function-onpdfopenmovie)**(String path) |
| void | **[OnPDFOpenSound](com.radaee.reader.PDFGLViewAct#function-onpdfopensound)**(int[] paras, String path) |
| void | **[OnPDFOpenAttachment](com.radaee.reader.PDFGLViewAct#function-onpdfopenattachment)**(String path) |
| void | **[OnPDFOpenRendition](com.radaee.reader.PDFGLViewAct#function-onpdfopenrendition)**(String path) |
| void | **[OnPDFOpen3D](com.radaee.reader.PDFGLViewAct#function-onpdfopen3d)**(String path) |
| void | **[OnPDFZoomStart](com.radaee.reader.PDFGLViewAct#function-onpdfzoomstart)**()<br>call when zoom start.  |
| void | **[OnPDFZoomEnd](com.radaee.reader.PDFGLViewAct#function-onpdfzoomend)**()<br>call when zoom end  |
| boolean | **[OnPDFDoubleTapped](com.radaee.reader.PDFGLViewAct#function-onpdfdoubletapped)**(int pageno, float x, float y) |
| void | **[OnPDFLongPressed](com.radaee.reader.PDFGLViewAct#function-onpdflongpressed)**(int pageno, float x, float y) |
| void | **[OnPDFSearchFinished](com.radaee.reader.PDFGLViewAct#function-onpdfsearchfinished)**(boolean found)<br>call when search finished.  |
| void | **[OnPDFPageDisplayed](com.radaee.reader.PDFGLViewAct#function-onpdfpagedisplayed)**(Canvas canvas, [ILayoutView.IVPage](com.radaee.view.ILayoutView.IVPage) vpage)<br>call when page displayed on screen.  |
| void | **[OnPDFPageRendered](com.radaee.reader.PDFGLViewAct#function-onpdfpagerendered)**([ILayoutView.IVPage](com.radaee.view.ILayoutView.IVPage) vpage)<br>call when page is rendered by backing thread.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[onActivityResult](com.radaee.reader.PDFGLViewAct#function-onactivityresult)**(int requestCode, int resultCode, Intent data) |
| void | **[onPause](com.radaee.reader.PDFGLViewAct#function-onpause)**() |
| void | **[onDestroy](com.radaee.reader.PDFGLViewAct#function-ondestroy)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [Document](com.radaee.pdf.Document) | **[ms_tran_doc](com.radaee.reader.PDFGLViewAct#variable-ms-tran-doc)**  |
| String | **[ms_tran_path](com.radaee.reader.PDFGLViewAct#variable-ms-tran-path)**  |

## Public Functions Documentation

### function onCreate

```java
public void onCreate(
    Bundle savedInstanceState
)
```


### function onResume

```java
public void onResume()
```


### function onSaveInstanceState

```java
public void onSaveInstanceState(
    Bundle savedInstanceState
)
```


### function onRestoreInstanceState

```java
public void onRestoreInstanceState(
    Bundle savedInstanceState
)
```


### function onBackPressed

```java
public void onBackPressed()
```


### function OnPDFPageModified

```java
public void OnPDFPageModified(
    int pageno
)
```

call when page changed. 

**Parameters**: 

  * **pageno** 


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFPageModified](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfpagemodified)


### function OnPDFPageChanged

```java
public void OnPDFPageChanged(
    int pageno
)
```

call when page scrolling. 

**Parameters**: 

  * **pageno** 


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFPageChanged](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfpagechanged)


### function OnPDFAnnotTapped

```java
public void OnPDFAnnotTapped(
    int pno,
    Annotation annot
)
```

call when annotation tapped. 

**Parameters**: 

  * **pno** 
  * **annot** 


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFAnnotTapped](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfannottapped)


### function OnPDFBlankTapped

```java
public void OnPDFBlankTapped(
    int pagebo
)
```

call when blank tapped on page, this mean not annotation tapped. 

**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFBlankTapped](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfblanktapped)


### function OnPDFSelectEnd

```java
public void OnPDFSelectEnd(
    String text
)
```

call select status end. 

**Parameters**: 

  * **text** selected text string 


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFSelectEnd](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfselectend)


### function OnPDFOpenURI

```java
public void OnPDFOpenURI(
    String uri
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFOpenURI](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopenuri)


### function OnPDFOpenJS

```java
public void OnPDFOpenJS(
    String js
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFOpenJS](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopenjs)


### function OnPDFOpenMovie

```java
public void OnPDFOpenMovie(
    String path
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFOpenMovie](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopenmovie)


### function OnPDFOpenSound

```java
public void OnPDFOpenSound(
    int[] paras,
    String path
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFOpenSound](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopensound)


### function OnPDFOpenAttachment

```java
public void OnPDFOpenAttachment(
    String path
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFOpenAttachment](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopenattachment)


### function OnPDFOpenRendition

```java
public void OnPDFOpenRendition(
    String path
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFOpenRendition](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopenrendition)


### function OnPDFOpen3D

```java
public void OnPDFOpen3D(
    String path
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFOpen3D](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopen3d)


### function OnPDFZoomStart

```java
public void OnPDFZoomStart()
```

call when zoom start. 

**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFZoomStart](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfzoomstart)


### function OnPDFZoomEnd

```java
public void OnPDFZoomEnd()
```

call when zoom end 

**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFZoomEnd](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfzoomend)


### function OnPDFDoubleTapped

```java
public boolean OnPDFDoubleTapped(
    int pageno,
    float x,
    float y
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFDoubleTapped](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfdoubletapped)


### function OnPDFLongPressed

```java
public void OnPDFLongPressed(
    int pageno,
    float x,
    float y
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFLongPressed](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdflongpressed)


### function OnPDFSearchFinished

```java
public void OnPDFSearchFinished(
    boolean found
)
```

call when search finished. 

**Parameters**: 

  * **found** 


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFSearchFinished](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfsearchfinished)


each search shall call back each time. 


### function OnPDFPageDisplayed

```java
public void OnPDFPageDisplayed(
    Canvas canvas,
    ILayoutView.IVPage vpage
)
```

call when page displayed on screen. 

**Parameters**: 

  * **canvas** 
  * **vpage** 


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFPageDisplayed](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfpagedisplayed)


### function OnPDFPageRendered

```java
public void OnPDFPageRendered(
    ILayoutView.IVPage vpage
)
```

call when page is rendered by backing thread. 

**Parameters**: 

  * **vpage** 


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFPageRendered](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfpagerendered)


## Protected Functions Documentation

### function onActivityResult

```java
protected void onActivityResult(
    int requestCode,
    int resultCode,
    Intent data
)
```


### function onPause

```java
protected void onPause()
```


### function onDestroy

```java
protected void onDestroy()
```


## Protected Attributes Documentation

### variable ms_tran_doc

```java
static Document ms_tran_doc;
```


### variable ms_tran_path

```java
static String ms_tran_path;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
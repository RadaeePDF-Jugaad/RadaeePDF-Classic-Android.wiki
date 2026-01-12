---
title: com.radaee.reader.AboutActivity
summary: Created by radaee on 2015/2/4. 

---

# com.radaee.reader.AboutActivity



Created by radaee on 2015/2/4. 

Inherits from Activity, [com.radaee.view.ILayoutView.PDFLayoutListener](com.radaee.view.ILayoutView.PDFLayoutListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[OnPDFPageModified](com.radaee.reader.AboutActivity#function-onpdfpagemodified)**(int pageno)<br>call when page changed.  |
| void | **[OnPDFPageChanged](com.radaee.reader.AboutActivity#function-onpdfpagechanged)**(int pageno)<br>call when page scrolling.  |
| void | **[OnPDFAnnotTapped](com.radaee.reader.AboutActivity#function-onpdfannottapped)**(int pageno, [Page.Annotation](com.radaee.pdf.Page.Annotation) annot) |
| void | **[OnPDFBlankTapped](com.radaee.reader.AboutActivity#function-onpdfblanktapped)**(int pagebo)<br>call when blank tapped on page, this mean not annotation tapped.  |
| void | **[OnPDFSelectEnd](com.radaee.reader.AboutActivity#function-onpdfselectend)**(String text)<br>call select status end.  |
| void | **[OnPDFOpenURI](com.radaee.reader.AboutActivity#function-onpdfopenuri)**(String uri) |
| void | **[OnPDFOpenJS](com.radaee.reader.AboutActivity#function-onpdfopenjs)**(String js) |
| void | **[OnPDFOpenMovie](com.radaee.reader.AboutActivity#function-onpdfopenmovie)**(String path) |
| void | **[OnPDFOpenSound](com.radaee.reader.AboutActivity#function-onpdfopensound)**(int[] paras, String path) |
| void | **[OnPDFOpenAttachment](com.radaee.reader.AboutActivity#function-onpdfopenattachment)**(String path) |
| void | **[OnPDFOpenRendition](com.radaee.reader.AboutActivity#function-onpdfopenrendition)**(String path) |
| void | **[OnPDFOpen3D](com.radaee.reader.AboutActivity#function-onpdfopen3d)**(String path) |
| void | **[OnPDFZoomStart](com.radaee.reader.AboutActivity#function-onpdfzoomstart)**()<br>call when zoom start.  |
| void | **[OnPDFZoomEnd](com.radaee.reader.AboutActivity#function-onpdfzoomend)**()<br>call when zoom end  |
| boolean | **[OnPDFDoubleTapped](com.radaee.reader.AboutActivity#function-onpdfdoubletapped)**(int pageno, float x, float y) |
| void | **[OnPDFSearchFinished](com.radaee.reader.AboutActivity#function-onpdfsearchfinished)**(boolean found)<br>call when search finished.  |
| void | **[OnPDFPageRendered](com.radaee.reader.AboutActivity#function-onpdfpagerendered)**([ILayoutView.IVPage](com.radaee.view.ILayoutView.IVPage) vpage)<br>call when page is rendered by backing thread.  |
| void | **[OnPDFLongPressed](com.radaee.reader.AboutActivity#function-onpdflongpressed)**(int pageno, float x, float y) |
| void | **[OnPDFPageDisplayed](com.radaee.reader.AboutActivity#function-onpdfpagedisplayed)**(Canvas canvas, [ILayoutView.IVPage](com.radaee.view.ILayoutView.IVPage) vpage)<br>call when page displayed on screen.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[onCreate](com.radaee.reader.AboutActivity#function-oncreate)**(Bundle savedInstanceState) |
| void | **[onDestroy](com.radaee.reader.AboutActivity#function-ondestroy)**() |

## Public Functions Documentation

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
    int pageno,
    Page.Annotation annot
)
```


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


### function OnPDFLongPressed

```java
public void OnPDFLongPressed(
    int pageno,
    float x,
    float y
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFLayoutListener.OnPDFLongPressed](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdflongpressed)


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


## Protected Functions Documentation

### function onCreate

```java
protected void onCreate(
    Bundle savedInstanceState
)
```


### function onDestroy

```java
protected void onDestroy()
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
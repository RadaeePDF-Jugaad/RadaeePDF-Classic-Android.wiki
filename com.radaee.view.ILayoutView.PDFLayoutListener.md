---
title: com.radaee.view.ILayoutView.PDFLayoutListener

---

# com.radaee.view.ILayoutView.PDFLayoutListener





Inherited by [com.radaee.reader.AboutActivity](com.radaee.reader.AboutActivity), [com.radaee.reader.PDFGLViewAct](com.radaee.reader.PDFGLViewAct), [com.radaee.reader.PDFViewAct](com.radaee.reader.PDFViewAct)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[OnPDFPageModified](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfpagemodified)**(int pageno)<br>call when page changed.  |
| void | **[OnPDFPageChanged](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfpagechanged)**(int pageno)<br>call when page scrolling.  |
| void | **[OnPDFAnnotTapped](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfannottapped)**(int pno, [Page.Annotation](com.radaee.pdf.Page.Annotation) annot)<br>call when annotation tapped.  |
| void | **[OnPDFBlankTapped](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfblanktapped)**(int pagebo)<br>call when blank tapped on page, this mean not annotation tapped.  |
| void | **[OnPDFSelectEnd](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfselectend)**(String text)<br>call select status end.  |
| void | **[OnPDFOpenURI](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopenuri)**(String uri) |
| void | **[OnPDFOpenJS](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopenjs)**(String js) |
| void | **[OnPDFOpenMovie](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopenmovie)**(String path) |
| void | **[OnPDFOpenSound](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopensound)**(int[] paras, String path) |
| void | **[OnPDFOpenAttachment](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopenattachment)**(String path) |
| void | **[OnPDFOpenRendition](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopenrendition)**(String path) |
| void | **[OnPDFOpen3D](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfopen3d)**(String path) |
| void | **[OnPDFZoomStart](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfzoomstart)**()<br>call when zoom start.  |
| void | **[OnPDFZoomEnd](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfzoomend)**()<br>call when zoom end  |
| boolean | **[OnPDFDoubleTapped](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfdoubletapped)**(int pagebo, float x, float y) |
| void | **[OnPDFLongPressed](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdflongpressed)**(int pagebo, float x, float y) |
| void | **[OnPDFSearchFinished](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfsearchfinished)**(boolean found)<br>call when search finished.  |
| void | **[OnPDFPageDisplayed](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfpagedisplayed)**(Canvas canvas, [IVPage](com.radaee.view.ILayoutView.IVPage) vpage)<br>call when page displayed on screen.  |
| void | **[OnPDFPageRendered](com.radaee.view.ILayoutView.PDFLayoutListener#function-onpdfpagerendered)**([IVPage](com.radaee.view.ILayoutView.IVPage) vpage)<br>call when page is rendered by backing thread.  |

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


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFPageModified](com.radaee.reader.AboutActivity#function-onpdfpagemodified), [com.radaee.reader.PDFGLViewAct.OnPDFPageModified](com.radaee.reader.PDFGLViewAct#function-onpdfpagemodified), [com.radaee.reader.PDFViewAct.OnPDFPageModified](com.radaee.reader.PDFViewAct#function-onpdfpagemodified)


### function OnPDFPageChanged

```java
public void OnPDFPageChanged(
    int pageno
)
```

call when page scrolling. 

**Parameters**: 

  * **pageno** 


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFPageChanged](com.radaee.reader.AboutActivity#function-onpdfpagechanged), [com.radaee.reader.PDFGLViewAct.OnPDFPageChanged](com.radaee.reader.PDFGLViewAct#function-onpdfpagechanged), [com.radaee.reader.PDFViewAct.OnPDFPageChanged](com.radaee.reader.PDFViewAct#function-onpdfpagechanged)


### function OnPDFAnnotTapped

```java
public void OnPDFAnnotTapped(
    int pno,
    Page.Annotation annot
)
```

call when annotation tapped. 

**Parameters**: 

  * **pno** 
  * **annot** 


**Reimplemented by**: [com.radaee.reader.PDFGLViewAct.OnPDFAnnotTapped](com.radaee.reader.PDFGLViewAct#function-onpdfannottapped), [com.radaee.reader.PDFViewAct.OnPDFAnnotTapped](com.radaee.reader.PDFViewAct#function-onpdfannottapped)


### function OnPDFBlankTapped

```java
public void OnPDFBlankTapped(
    int pagebo
)
```

call when blank tapped on page, this mean not annotation tapped. 

**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFBlankTapped](com.radaee.reader.AboutActivity#function-onpdfblanktapped), [com.radaee.reader.PDFGLViewAct.OnPDFBlankTapped](com.radaee.reader.PDFGLViewAct#function-onpdfblanktapped), [com.radaee.reader.PDFViewAct.OnPDFBlankTapped](com.radaee.reader.PDFViewAct#function-onpdfblanktapped)


### function OnPDFSelectEnd

```java
public void OnPDFSelectEnd(
    String text
)
```

call select status end. 

**Parameters**: 

  * **text** selected text string 


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFSelectEnd](com.radaee.reader.AboutActivity#function-onpdfselectend), [com.radaee.reader.PDFGLViewAct.OnPDFSelectEnd](com.radaee.reader.PDFGLViewAct#function-onpdfselectend), [com.radaee.reader.PDFViewAct.OnPDFSelectEnd](com.radaee.reader.PDFViewAct#function-onpdfselectend)


### function OnPDFOpenURI

```java
public void OnPDFOpenURI(
    String uri
)
```


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFOpenURI](com.radaee.reader.AboutActivity#function-onpdfopenuri), [com.radaee.reader.PDFGLViewAct.OnPDFOpenURI](com.radaee.reader.PDFGLViewAct#function-onpdfopenuri), [com.radaee.reader.PDFViewAct.OnPDFOpenURI](com.radaee.reader.PDFViewAct#function-onpdfopenuri)


### function OnPDFOpenJS

```java
public void OnPDFOpenJS(
    String js
)
```


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFOpenJS](com.radaee.reader.AboutActivity#function-onpdfopenjs), [com.radaee.reader.PDFGLViewAct.OnPDFOpenJS](com.radaee.reader.PDFGLViewAct#function-onpdfopenjs), [com.radaee.reader.PDFViewAct.OnPDFOpenJS](com.radaee.reader.PDFViewAct#function-onpdfopenjs)


### function OnPDFOpenMovie

```java
public void OnPDFOpenMovie(
    String path
)
```


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFOpenMovie](com.radaee.reader.AboutActivity#function-onpdfopenmovie), [com.radaee.reader.PDFGLViewAct.OnPDFOpenMovie](com.radaee.reader.PDFGLViewAct#function-onpdfopenmovie), [com.radaee.reader.PDFViewAct.OnPDFOpenMovie](com.radaee.reader.PDFViewAct#function-onpdfopenmovie)


### function OnPDFOpenSound

```java
public void OnPDFOpenSound(
    int[] paras,
    String path
)
```


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFOpenSound](com.radaee.reader.AboutActivity#function-onpdfopensound), [com.radaee.reader.PDFGLViewAct.OnPDFOpenSound](com.radaee.reader.PDFGLViewAct#function-onpdfopensound), [com.radaee.reader.PDFViewAct.OnPDFOpenSound](com.radaee.reader.PDFViewAct#function-onpdfopensound)


### function OnPDFOpenAttachment

```java
public void OnPDFOpenAttachment(
    String path
)
```


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFOpenAttachment](com.radaee.reader.AboutActivity#function-onpdfopenattachment), [com.radaee.reader.PDFGLViewAct.OnPDFOpenAttachment](com.radaee.reader.PDFGLViewAct#function-onpdfopenattachment), [com.radaee.reader.PDFViewAct.OnPDFOpenAttachment](com.radaee.reader.PDFViewAct#function-onpdfopenattachment)


### function OnPDFOpenRendition

```java
public void OnPDFOpenRendition(
    String path
)
```


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFOpenRendition](com.radaee.reader.AboutActivity#function-onpdfopenrendition), [com.radaee.reader.PDFGLViewAct.OnPDFOpenRendition](com.radaee.reader.PDFGLViewAct#function-onpdfopenrendition), [com.radaee.reader.PDFViewAct.OnPDFOpenRendition](com.radaee.reader.PDFViewAct#function-onpdfopenrendition)


### function OnPDFOpen3D

```java
public void OnPDFOpen3D(
    String path
)
```


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFOpen3D](com.radaee.reader.AboutActivity#function-onpdfopen3d), [com.radaee.reader.PDFGLViewAct.OnPDFOpen3D](com.radaee.reader.PDFGLViewAct#function-onpdfopen3d), [com.radaee.reader.PDFViewAct.OnPDFOpen3D](com.radaee.reader.PDFViewAct#function-onpdfopen3d)


### function OnPDFZoomStart

```java
public void OnPDFZoomStart()
```

call when zoom start. 

**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFZoomStart](com.radaee.reader.AboutActivity#function-onpdfzoomstart), [com.radaee.reader.PDFGLViewAct.OnPDFZoomStart](com.radaee.reader.PDFGLViewAct#function-onpdfzoomstart), [com.radaee.reader.PDFViewAct.OnPDFZoomStart](com.radaee.reader.PDFViewAct#function-onpdfzoomstart)


### function OnPDFZoomEnd

```java
public void OnPDFZoomEnd()
```

call when zoom end 

**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFZoomEnd](com.radaee.reader.AboutActivity#function-onpdfzoomend), [com.radaee.reader.PDFGLViewAct.OnPDFZoomEnd](com.radaee.reader.PDFGLViewAct#function-onpdfzoomend), [com.radaee.reader.PDFViewAct.OnPDFZoomEnd](com.radaee.reader.PDFViewAct#function-onpdfzoomend)


### function OnPDFDoubleTapped

```java
public boolean OnPDFDoubleTapped(
    int pagebo,
    float x,
    float y
)
```


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFDoubleTapped](com.radaee.reader.AboutActivity#function-onpdfdoubletapped), [com.radaee.reader.PDFGLViewAct.OnPDFDoubleTapped](com.radaee.reader.PDFGLViewAct#function-onpdfdoubletapped), [com.radaee.reader.PDFViewAct.OnPDFDoubleTapped](com.radaee.reader.PDFViewAct#function-onpdfdoubletapped)


### function OnPDFLongPressed

```java
public void OnPDFLongPressed(
    int pagebo,
    float x,
    float y
)
```


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFLongPressed](com.radaee.reader.AboutActivity#function-onpdflongpressed), [com.radaee.reader.PDFGLViewAct.OnPDFLongPressed](com.radaee.reader.PDFGLViewAct#function-onpdflongpressed), [com.radaee.reader.PDFViewAct.OnPDFLongPressed](com.radaee.reader.PDFViewAct#function-onpdflongpressed)


### function OnPDFSearchFinished

```java
public void OnPDFSearchFinished(
    boolean found
)
```

call when search finished. 

**Parameters**: 

  * **found** 


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFSearchFinished](com.radaee.reader.AboutActivity#function-onpdfsearchfinished), [com.radaee.reader.PDFGLViewAct.OnPDFSearchFinished](com.radaee.reader.PDFGLViewAct#function-onpdfsearchfinished), [com.radaee.reader.PDFViewAct.OnPDFSearchFinished](com.radaee.reader.PDFViewAct#function-onpdfsearchfinished)


each search shall call back each time. 


### function OnPDFPageDisplayed

```java
public void OnPDFPageDisplayed(
    Canvas canvas,
    IVPage vpage
)
```

call when page displayed on screen. 

**Parameters**: 

  * **canvas** 
  * **vpage** 


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFPageDisplayed](com.radaee.reader.AboutActivity#function-onpdfpagedisplayed), [com.radaee.reader.PDFGLViewAct.OnPDFPageDisplayed](com.radaee.reader.PDFGLViewAct#function-onpdfpagedisplayed), [com.radaee.reader.PDFViewAct.OnPDFPageDisplayed](com.radaee.reader.PDFViewAct#function-onpdfpagedisplayed)


### function OnPDFPageRendered

```java
public void OnPDFPageRendered(
    IVPage vpage
)
```

call when page is rendered by backing thread. 

**Parameters**: 

  * **vpage** 


**Reimplemented by**: [com.radaee.reader.AboutActivity.OnPDFPageRendered](com.radaee.reader.AboutActivity#function-onpdfpagerendered), [com.radaee.reader.PDFGLViewAct.OnPDFPageRendered](com.radaee.reader.PDFGLViewAct#function-onpdfpagerendered), [com.radaee.reader.PDFViewAct.OnPDFPageRendered](com.radaee.reader.PDFViewAct#function-onpdfpagerendered)


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
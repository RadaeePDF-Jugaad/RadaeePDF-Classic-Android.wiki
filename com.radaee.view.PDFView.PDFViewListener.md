---
title: com.radaee.view.PDFView.PDFViewListener
summary: call-back listener class 

---

# com.radaee.view.PDFView.PDFViewListener



call-back listener class  [More...](#detailed-description)

Inherited by [com.radaee.util.PDFThumbView](com.radaee.util.PDFThumbView)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[OnPDFPageChanged](com.radaee.view.PDFView.PDFViewListener#function-onpdfpagechanged)**(int pageno)<br>fired when page changed.  |
| boolean | **[OnPDFDoubleTapped](com.radaee.view.PDFView.PDFViewListener#function-onpdfdoubletapped)**(float x, float y)<br>fired when double tapped.  |
| boolean | **[OnPDFSingleTapped](com.radaee.view.PDFView.PDFViewListener#function-onpdfsingletapped)**(float x, float y)<br>fired when single tapped.  |
| void | **[OnPDFLongPressed](com.radaee.view.PDFView.PDFViewListener#function-onpdflongpressed)**(float x, float y)<br>fired when long pressed.  |
| void | **[OnPDFShowPressed](com.radaee.view.PDFView.PDFViewListener#function-onpdfshowpressed)**(float x, float y)<br>fired when tapped without moving.  |
| void | **[OnPDFSelectEnd](com.radaee.view.PDFView.PDFViewListener#function-onpdfselectend)**()<br>fired when text selecting end.  |
| void | **[OnPDFFound](com.radaee.view.PDFView.PDFViewListener#function-onpdffound)**(boolean found)<br>fired when searching end.  |
| void | **[OnPDFInvalidate](com.radaee.view.PDFView.PDFViewListener#function-onpdfinvalidate)**(boolean post)<br>notify to redraw the view  |
| void | **[OnPDFPageDisplayed](com.radaee.view.PDFView.PDFViewListener#function-onpdfpagedisplayed)**(Canvas canvas, [PDFVPage](com.radaee.view.PDFVPage) vpage)<br>fired when a page displayed.  |
| void | **[OnPDFSelecting](com.radaee.view.PDFView.PDFViewListener#function-onpdfselecting)**(Canvas canvas, int[] rect1, int[] rect2)<br>fired when selecting.  |
| void | **[OnPDFZoomStart](com.radaee.view.PDFView.PDFViewListener#function-onpdfzoomstart)**() |
| void | **[OnPDFZoomEnd](com.radaee.view.PDFView.PDFViewListener#function-onpdfzoomend)**() |
| void | **[OnPDFPageRendered](com.radaee.view.PDFView.PDFViewListener#function-onpdfpagerendered)**(int pageno) |

## Detailed Description

```java
public interface com.radaee.view.PDFView.PDFViewListener;
```

call-back listener class 

**Author**: radaee 
## Public Functions Documentation

### function OnPDFPageChanged

```java
public void OnPDFPageChanged(
    int pageno
)
```

fired when page changed. 

**Parameters**: 

  * **pageno** 0 based pageno.


**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFPageChanged](com.radaee.util.PDFThumbView#function-onpdfpagechanged)


### function OnPDFDoubleTapped

```java
public boolean OnPDFDoubleTapped(
    float x,
    float y
)
```

fired when double tapped. 

**Parameters**: 

  * **x** x coordinate 
  * **y** y coordinate 


**Return**: true, if process it, or skipped. 

**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFDoubleTapped](com.radaee.util.PDFThumbView#function-onpdfdoubletapped)


### function OnPDFSingleTapped

```java
public boolean OnPDFSingleTapped(
    float x,
    float y
)
```

fired when single tapped. 

**Parameters**: 

  * **x** x coordinate 
  * **y** y coordinate 


**Return**: true, if process it, or skipped. 

**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFSingleTapped](com.radaee.util.PDFThumbView#function-onpdfsingletapped)


### function OnPDFLongPressed

```java
public void OnPDFLongPressed(
    float x,
    float y
)
```

fired when long pressed. 

**Parameters**: 

  * **x** x coordinate 
  * **y** y coordinate 


**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFLongPressed](com.radaee.util.PDFThumbView#function-onpdflongpressed)


### function OnPDFShowPressed

```java
public void OnPDFShowPressed(
    float x,
    float y
)
```

fired when tapped without moving. 

**Parameters**: 

  * **x** x coordinate 
  * **y** y coordinate 


**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFShowPressed](com.radaee.util.PDFThumbView#function-onpdfshowpressed)


### function OnPDFSelectEnd

```java
public void OnPDFSelectEnd()
```

fired when text selecting end. 

**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFSelectEnd](com.radaee.util.PDFThumbView#function-onpdfselectend)


### function OnPDFFound

```java
public void OnPDFFound(
    boolean found
)
```

fired when searching end. 

**Parameters**: 

  * **found** true if found, otherwise pass false. 


**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFFound](com.radaee.util.PDFThumbView#function-onpdffound)


### function OnPDFInvalidate

```java
public void OnPDFInvalidate(
    boolean post
)
```

notify to redraw the view 

**Parameters**: 

  * **post** whether post invalidate? 


**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFInvalidate](com.radaee.util.PDFThumbView#function-onpdfinvalidate)


### function OnPDFPageDisplayed

```java
public void OnPDFPageDisplayed(
    Canvas canvas,
    PDFVPage vpage
)
```

fired when a page displayed. 

**Parameters**: 

  * **vpage** 


**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFPageDisplayed](com.radaee.util.PDFThumbView#function-onpdfpagedisplayed)


### function OnPDFSelecting

```java
public void OnPDFSelecting(
    Canvas canvas,
    int[] rect1,
    int[] rect2
)
```

fired when selecting. 

**Parameters**: 

  * **canvas** Canvas object to draw. 
  * **rect1** first char's location, in Canvas coordinate. 
  * **rect2** last char's location, in Canvas coordinate. 


**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFSelecting](com.radaee.util.PDFThumbView#function-onpdfselecting)


### function OnPDFZoomStart

```java
public void OnPDFZoomStart()
```


**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFZoomStart](com.radaee.util.PDFThumbView#function-onpdfzoomstart)


### function OnPDFZoomEnd

```java
public void OnPDFZoomEnd()
```


**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFZoomEnd](com.radaee.util.PDFThumbView#function-onpdfzoomend)


### function OnPDFPageRendered

```java
public void OnPDFPageRendered(
    int pageno
)
```


**Reimplemented by**: [com.radaee.util.PDFThumbView.OnPDFPageRendered](com.radaee.util.PDFThumbView#function-onpdfpagerendered)


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
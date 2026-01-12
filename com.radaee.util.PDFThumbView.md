---
title: com.radaee.util.PDFThumbView

---

# com.radaee.util.PDFThumbView





Inherits from View, [com.radaee.view.PDFView.PDFViewListener](com.radaee.view.PDFView.PDFViewListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFThumbView](com.radaee.util.PDFThumbView#function-pdfthumbview)**(Context context, AttributeSet attrs) |
| void | **[OnPDFPageRendered](com.radaee.util.PDFThumbView#function-onpdfpagerendered)**(int pageno) |
| void | **[OnPDFPageChanged](com.radaee.util.PDFThumbView#function-onpdfpagechanged)**(int pageno)<br>fired when page changed.  |
| boolean | **[OnPDFDoubleTapped](com.radaee.util.PDFThumbView#function-onpdfdoubletapped)**(float x, float y)<br>fired when double tapped.  |
| boolean | **[OnPDFSingleTapped](com.radaee.util.PDFThumbView#function-onpdfsingletapped)**(float x, float y)<br>fired when single tapped.  |
| void | **[OnPDFLongPressed](com.radaee.util.PDFThumbView#function-onpdflongpressed)**(float x, float y)<br>fired when long pressed.  |
| void | **[OnPDFShowPressed](com.radaee.util.PDFThumbView#function-onpdfshowpressed)**(float x, float y)<br>fired when tapped without moving.  |
| void | **[OnPDFSelectEnd](com.radaee.util.PDFThumbView#function-onpdfselectend)**()<br>fired when text selecting end.  |
| void | **[OnPDFFound](com.radaee.util.PDFThumbView#function-onpdffound)**(boolean found)<br>fired when searching end.  |
| void | **[OnPDFInvalidate](com.radaee.util.PDFThumbView#function-onpdfinvalidate)**(boolean post)<br>notify to redraw the view  |
| void | **[computeScroll](com.radaee.util.PDFThumbView#function-computescroll)**() |
| boolean | **[onTouchEvent](com.radaee.util.PDFThumbView#function-ontouchevent)**(MotionEvent event) |
| void | **[thumbOpen](com.radaee.util.PDFThumbView#function-thumbopen)**([Document](com.radaee.pdf.Document) doc, [PDFThumbListener](com.radaee.view.PDFViewThumb.PDFThumbListener) listener, boolean isRTL) |
| void | **[thumbOpen](com.radaee.util.PDFThumbView#function-thumbopen)**([Document](com.radaee.pdf.Document) doc, [PDFThumbListener](com.radaee.view.PDFViewThumb.PDFThumbListener) listener, int thumbHeight, int orientation, int bgColor, int gap) |
| void | **[thumbClose](com.radaee.util.PDFThumbView#function-thumbclose)**() |
| void | **[thumbSave](com.radaee.util.PDFThumbView#function-thumbsave)**() |
| void | **[thumbRestore](com.radaee.util.PDFThumbView#function-thumbrestore)**() |
| void | **[thumbGotoPage](com.radaee.util.PDFThumbView#function-thumbgotopage)**(int pageno)<br>set selected page and goto the page  |
| void | **[thumbUpdatePage](com.radaee.util.PDFThumbView#function-thumbupdatepage)**(int pageno)<br>render a page again, after page is edited.  |
| void | **[thumbSetBmpFormat](com.radaee.util.PDFThumbView#function-thumbsetbmpformat)**(Bitmap.Config format) |
| void | **[OnPDFPageDisplayed](com.radaee.util.PDFThumbView#function-onpdfpagedisplayed)**(Canvas canvas, [PDFVPage](com.radaee.view.PDFVPage) vpage)<br>fired when a page displayed.  |
| void | **[OnPDFSelecting](com.radaee.util.PDFThumbView#function-onpdfselecting)**(Canvas canvas, int[] rect1, int[] rect2)<br>fired when selecting.  |
| void | **[OnPDFZoomStart](com.radaee.util.PDFThumbView#function-onpdfzoomstart)**() |
| void | **[OnPDFZoomEnd](com.radaee.util.PDFThumbView#function-onpdfzoomend)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[onDraw](com.radaee.util.PDFThumbView#function-ondraw)**(Canvas canvas) |
| void | **[onSizeChanged](com.radaee.util.PDFThumbView#function-onsizechanged)**(int w, int h, int oldw, int oldh) |
| void | **[finalize](com.radaee.util.PDFThumbView#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [PDFViewThumb](com.radaee.view.PDFViewThumb) | **[m_thumb](com.radaee.util.PDFThumbView#variable-m-thumb)**  |

## Public Functions Documentation

### function PDFThumbView

```java
public PDFThumbView(
    Context context,
    AttributeSet attrs
)
```


### function OnPDFPageRendered

```java
public void OnPDFPageRendered(
    int pageno
)
```


**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFPageRendered](com.radaee.view.PDFView.PDFViewListener#function-onpdfpagerendered)


### function OnPDFPageChanged

```java
public void OnPDFPageChanged(
    int pageno
)
```

fired when page changed. 

**Parameters**: 

  * **pageno** 0 based pageno.


**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFPageChanged](com.radaee.view.PDFView.PDFViewListener#function-onpdfpagechanged)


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

**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFDoubleTapped](com.radaee.view.PDFView.PDFViewListener#function-onpdfdoubletapped)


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

**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFSingleTapped](com.radaee.view.PDFView.PDFViewListener#function-onpdfsingletapped)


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


**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFLongPressed](com.radaee.view.PDFView.PDFViewListener#function-onpdflongpressed)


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


**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFShowPressed](com.radaee.view.PDFView.PDFViewListener#function-onpdfshowpressed)


### function OnPDFSelectEnd

```java
public void OnPDFSelectEnd()
```

fired when text selecting end. 

**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFSelectEnd](com.radaee.view.PDFView.PDFViewListener#function-onpdfselectend)


### function OnPDFFound

```java
public void OnPDFFound(
    boolean found
)
```

fired when searching end. 

**Parameters**: 

  * **found** true if found, otherwise pass false. 


**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFFound](com.radaee.view.PDFView.PDFViewListener#function-onpdffound)


### function OnPDFInvalidate

```java
public void OnPDFInvalidate(
    boolean post
)
```

notify to redraw the view 

**Parameters**: 

  * **post** whether post invalidate? 


**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFInvalidate](com.radaee.view.PDFView.PDFViewListener#function-onpdfinvalidate)


### function computeScroll

```java
public void computeScroll()
```


### function onTouchEvent

```java
public boolean onTouchEvent(
    MotionEvent event
)
```


### function thumbOpen

```java
public void thumbOpen(
    Document doc,
    PDFThumbListener listener,
    boolean isRTL
)
```


### function thumbOpen

```java
public void thumbOpen(
    Document doc,
    PDFThumbListener listener,
    int thumbHeight,
    int orientation,
    int bgColor,
    int gap
)
```


### function thumbClose

```java
public void thumbClose()
```


### function thumbSave

```java
public void thumbSave()
```


### function thumbRestore

```java
public void thumbRestore()
```


### function thumbGotoPage

```java
public void thumbGotoPage(
    int pageno
)
```

set selected page and goto the page 

**Parameters**: 

  * **pageno** 0 based page NO. 


### function thumbUpdatePage

```java
public void thumbUpdatePage(
    int pageno
)
```

render a page again, after page is edited. 

**Parameters**: 

  * **pageno** 0 based page NO. 


### function thumbSetBmpFormat

```java
public void thumbSetBmpFormat(
    Bitmap.Config format
)
```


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


**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFPageDisplayed](com.radaee.view.PDFView.PDFViewListener#function-onpdfpagedisplayed)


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


**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFSelecting](com.radaee.view.PDFView.PDFViewListener#function-onpdfselecting)


### function OnPDFZoomStart

```java
public void OnPDFZoomStart()
```


**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFZoomStart](com.radaee.view.PDFView.PDFViewListener#function-onpdfzoomstart)


### function OnPDFZoomEnd

```java
public void OnPDFZoomEnd()
```


**Reimplements**: [com.radaee.view.PDFView.PDFViewListener.OnPDFZoomEnd](com.radaee.view.PDFView.PDFViewListener#function-onpdfzoomend)


## Protected Functions Documentation

### function onDraw

```java
protected void onDraw(
    Canvas canvas
)
```


### function onSizeChanged

```java
protected void onSizeChanged(
    int w,
    int h,
    int oldw,
    int oldh
)
```


### function finalize

```java
protected void finalize()
```


## Protected Attributes Documentation

### variable m_thumb

```java
PDFViewThumb m_thumb;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
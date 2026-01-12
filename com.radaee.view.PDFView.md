---
title: com.radaee.view.PDFView

---

# com.radaee.view.PDFView





Inherited by [com.radaee.view.PDFViewCurl](com.radaee.view.PDFViewCurl), [com.radaee.view.PDFViewDual](com.radaee.view.PDFViewDual), [com.radaee.view.PDFViewHorz](com.radaee.view.PDFViewHorz), [com.radaee.view.PDFViewReflow](com.radaee.view.PDFViewReflow), [com.radaee.view.PDFViewThumb](com.radaee.view.PDFViewThumb), [com.radaee.view.PDFViewVert](com.radaee.view.PDFViewVert)

## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[PDFViewListener](com.radaee.view.PDFView.PDFViewListener)** <br>call-back listener class  |
| class | **[PDFPos](com.radaee.view.PDFView.PDFPos)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFView](com.radaee.view.PDFView#function-pdfview)**(Context context) |
| void | **[vSetBackColor](com.radaee.view.PDFView#function-vsetbackcolor)**(int color) |
| void | **[vSetPageGap](com.radaee.view.PDFView#function-vsetpagegap)**(int gap) |
| void | **[vResize](com.radaee.view.PDFView#function-vresize)**(int w, int h) |
| boolean | **[vMovingFinished](com.radaee.view.PDFView#function-vmovingfinished)**() |
| void | **[vComputeScroll](com.radaee.view.PDFView#function-vcomputescroll)**() |
| void | **[vDraw](com.radaee.view.PDFView#function-vdraw)**(Canvas canvas) |
| void | **[vOpen](com.radaee.view.PDFView#function-vopen)**([Document](com.radaee.pdf.Document) doc, int page_gap, int back_color, [PDFViewListener](com.radaee.view.PDFView.PDFViewListener) listener) |
| void | **[vSetBmpFormat](com.radaee.view.PDFView#function-vsetbmpformat)**(Config format) |
| void | **[vClose](com.radaee.view.PDFView#function-vclose)**() |
| boolean | **[vTouchEvent](com.radaee.view.PDFView#function-vtouchevent)**(MotionEvent event) |
| [PDFVPage](com.radaee.view.PDFVPage) | **[vGetPage](com.radaee.view.PDFView#function-vgetpage)**(int pageno)<br>implement by derived class.  |
| [PDFPos](com.radaee.view.PDFView.PDFPos) | **[vGetPos](com.radaee.view.PDFView#function-vgetpos)**(int vx, int vy)<br>get Position from point in view coordinate, implement in derived class.  |
| void | **[vSetPos](com.radaee.view.PDFView#function-vsetpos)**([PDFPos](com.radaee.view.PDFView.PDFPos) pos, int vx, int vy)<br>set Position to point in view coordinate, implement in derived class.  |
| void | **[vGotoPage](com.radaee.view.PDFView#function-vgotopage)**(int pageno) |
| void | **[vSetScale](com.radaee.view.PDFView#function-vsetscale)**(float scale, float fx, float fy)<br>zoom operations  |
| float | **[vGetScale](com.radaee.view.PDFView#function-vgetscale)**()<br>get absolute scale value between [vGetMinScale, vGetMaxScale]  |
| float | **[vGetMinScale](com.radaee.view.PDFView#function-vgetminscale)**() |
| float | **[vGetMaxScale](com.radaee.view.PDFView#function-vgetmaxscale)**() |
| void | **[vRenderSync](com.radaee.view.PDFView#function-vrendersync)**([PDFVPage](com.radaee.view.PDFVPage) page) |
| void | **[vRenderAsync](com.radaee.view.PDFView#function-vrenderasync)**([PDFVPage](com.radaee.view.PDFVPage) page)<br>render page again, after page modified.  |
| void | **[vSetLock](com.radaee.view.PDFView#function-vsetlock)**(int lock)<br>set locks  |
| int | **[vGetLock](com.radaee.view.PDFView#function-vgetlock)**()<br>return lock status.  |
| void | **[vSetSel](com.radaee.view.PDFView#function-vsetsel)**(float x1, float y1, float x2, float y2) |
| String | **[vGetSel](com.radaee.view.PDFView#function-vgetsel)**() |
| void | **[vClearSel](com.radaee.view.PDFView#function-vclearsel)**() |
| void | **[vSetSelStatus](com.radaee.view.PDFView#function-vsetselstatus)**(boolean set) |
| boolean | **[vSetSelMarkup](com.radaee.view.PDFView#function-vsetselmarkup)**(int type)<br>set current selected text as text-markup annotation.  |
| void | **[vFindStart](com.radaee.view.PDFView#function-vfindstart)**(String key, boolean match_case, boolean whole_word) |
| int | **[vFind](com.radaee.view.PDFView#function-vfind)**(int dir) |
| void | **[vFindEnd](com.radaee.view.PDFView#function-vfindend)**() |
| void | **[vCenterPage](com.radaee.view.PDFView#function-vcenterpage)**(int pageno)<br>scroll and center the page.  |
| final int | **[vGetX](com.radaee.view.PDFView#function-vgetx)**() |
| final int | **[vGetY](com.radaee.view.PDFView#function-vgety)**() |
| final int | **[vGetWinW](com.radaee.view.PDFView#function-vgetwinw)**() |
| final int | **[vGetWinH](com.radaee.view.PDFView#function-vgetwinh)**() |
| final int | **[vGetDocW](com.radaee.view.PDFView#function-vgetdocw)**() |
| final int | **[vGetDocH](com.radaee.view.PDFView#function-vgetdoch)**() |
| void | **[vSetX](com.radaee.view.PDFView#function-vsetx)**(int x) |
| void | **[vSetY](com.radaee.view.PDFView#function-vsety)**(int y) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[vOnTimer](com.radaee.view.PDFView#function-vontimer)**(Object obj) |
| void | **[vFlushRange](com.radaee.view.PDFView#function-vflushrange)**() |
| boolean | **[vSingleTap](com.radaee.view.PDFView#function-vsingletap)**(float x, float y) |
| boolean | **[motionNormal](com.radaee.view.PDFView#function-motionnormal)**(MotionEvent event) |
| void | **[vLayout](com.radaee.view.PDFView#function-vlayout)**()<br>implement by derived class.  |
| int | **[vGetPage](com.radaee.view.PDFView#function-vgetpage)**(int vx, int vy) |
| boolean | **[vOnFling](com.radaee.view.PDFView#function-vonfling)**(float dx, float dy, float velocityX, float velocityY) |
| void | **[vOnMoveEnd](com.radaee.view.PDFView#function-vonmoveend)**(int x, int y) |
| void | **[vOnZoomEnd](com.radaee.view.PDFView#function-vonzoomend)**() |
| void | **[vFindGoto](com.radaee.view.PDFView#function-vfindgoto)**() |
| void | **[finalize](com.radaee.view.PDFView#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| final int | **[STA_NONE](com.radaee.view.PDFView#variable-sta-none)**  |
| final int | **[STA_MOVING](com.radaee.view.PDFView#variable-sta-moving)**  |
| final int | **[STA_ZOOM](com.radaee.view.PDFView#variable-sta-zoom)**  |
| final int | **[STA_SELECT](com.radaee.view.PDFView#variable-sta-select)**  |
| final int | **[STA_CURLING](com.radaee.view.PDFView#variable-sta-curling)**  |
| Config | **[m_bmp_format](com.radaee.view.PDFView#variable-m-bmp-format)**  |
| [Document](com.radaee.pdf.Document) | **[m_doc](com.radaee.view.PDFView#variable-m-doc)**  |
| Scroller | **[m_scroller](com.radaee.view.PDFView#variable-m-scroller)**  |
| int | **[m_w](com.radaee.view.PDFView#variable-m-w)**  |
| int | **[m_h](com.radaee.view.PDFView#variable-m-h)**  |
| int | **[m_docw](com.radaee.view.PDFView#variable-m-docw)**  |
| int | **[m_doch](com.radaee.view.PDFView#variable-m-doch)**  |
| int | **[m_lock](com.radaee.view.PDFView#variable-m-lock)**  |
| Bitmap | **[m_bmp](com.radaee.view.PDFView#variable-m-bmp)**  |
| [PDFVThread](com.radaee.view.PDFVThread) | **[m_thread](com.radaee.view.PDFView#variable-m-thread)**  |
| [PDFVFinder](com.radaee.view.PDFVFinder) | **[m_finder](com.radaee.view.PDFView#variable-m-finder)**  |
| float | **[m_scale](com.radaee.view.PDFView#variable-m-scale)**  |
| float | **[m_scale_min](com.radaee.view.PDFView#variable-m-scale-min)**  |
| float | **[m_scale_max](com.radaee.view.PDFView#variable-m-scale-max)**  |
| int | **[m_page_gap](com.radaee.view.PDFView#variable-m-page-gap)**  |
| [PDFVPage](com.radaee.view.PDFVPage)[] | **[m_pages](com.radaee.view.PDFView#variable-m-pages)**  |
| int | **[m_back](com.radaee.view.PDFView#variable-m-back)**  |
| int | **[m_status](com.radaee.view.PDFView#variable-m-status)**  |
| boolean | **[m_drawbmp](com.radaee.view.PDFView#variable-m-drawbmp)**  |
| [PDFViewListener](com.radaee.view.PDFView.PDFViewListener) | **[m_listener](com.radaee.view.PDFView#variable-m-listener)**  |
| Handler | **[m_hand_ui](com.radaee.view.PDFView#variable-m-hand-ui)**  |
| int | **[m_prange_start](com.radaee.view.PDFView#variable-m-prange-start)**  |
| int | **[m_prange_end](com.radaee.view.PDFView#variable-m-prange-end)**  |
| int | **[m_pageno](com.radaee.view.PDFView#variable-m-pageno)**  |
| [BMP](com.radaee.pdf.BMP) | **[m_draw_bmp](com.radaee.view.PDFView#variable-m-draw-bmp)**  |
| float | **[m_holdx](com.radaee.view.PDFView#variable-m-holdx)**  |
| float | **[m_holdy](com.radaee.view.PDFView#variable-m-holdy)**  |
| float | **[m_holdsx](com.radaee.view.PDFView#variable-m-holdsx)**  |
| float | **[m_holdsy](com.radaee.view.PDFView#variable-m-holdsy)**  |

## Public Functions Documentation

### function PDFView

```java
public PDFView(
    Context context
)
```


### function vSetBackColor

```java
public void vSetBackColor(
    int color
)
```


### function vSetPageGap

```java
public void vSetPageGap(
    int gap
)
```


### function vResize

```java
public void vResize(
    int w,
    int h
)
```


**Reimplemented by**: [com.radaee.view.PDFViewDual.vResize](com.radaee.view.PDFViewDual#function-vresize), [com.radaee.view.PDFViewHorz.vResize](com.radaee.view.PDFViewHorz#function-vresize), [com.radaee.view.PDFViewThumb.vResize](com.radaee.view.PDFViewThumb#function-vresize)


### function vMovingFinished

```java
public boolean vMovingFinished()
```


### function vComputeScroll

```java
public void vComputeScroll()
```


### function vDraw

```java
public void vDraw(
    Canvas canvas
)
```


**Reimplemented by**: [com.radaee.view.PDFViewCurl.vDraw](com.radaee.view.PDFViewCurl#function-vdraw), [com.radaee.view.PDFViewReflow.vDraw](com.radaee.view.PDFViewReflow#function-vdraw), [com.radaee.view.PDFViewThumb.vDraw](com.radaee.view.PDFViewThumb#function-vdraw)


### function vOpen

```java
public void vOpen(
    Document doc,
    int page_gap,
    int back_color,
    PDFViewListener listener
)
```


**Reimplemented by**: [com.radaee.view.PDFViewCurl.vOpen](com.radaee.view.PDFViewCurl#function-vopen), [com.radaee.view.PDFViewDual.vOpen](com.radaee.view.PDFViewDual#function-vopen), [com.radaee.view.PDFViewHorz.vOpen](com.radaee.view.PDFViewHorz#function-vopen), [com.radaee.view.PDFViewReflow.vOpen](com.radaee.view.PDFViewReflow#function-vopen), [com.radaee.view.PDFViewThumb.vOpen](com.radaee.view.PDFViewThumb#function-vopen)


### function vSetBmpFormat

```java
public void vSetBmpFormat(
    Config format
)
```


### function vClose

```java
public void vClose()
```


**Reimplemented by**: [com.radaee.view.PDFViewCurl.vClose](com.radaee.view.PDFViewCurl#function-vclose), [com.radaee.view.PDFViewReflow.vClose](com.radaee.view.PDFViewReflow#function-vclose), [com.radaee.view.PDFViewThumb.vClose](com.radaee.view.PDFViewThumb#function-vclose)


### function vTouchEvent

```java
public boolean vTouchEvent(
    MotionEvent event
)
```


### function vGetPage

```java
public PDFVPage vGetPage(
    int pageno
)
```

implement by derived class. 

### function vGetPos

```java
public PDFPos vGetPos(
    int vx,
    int vy
)
```

get Position from point in view coordinate, implement in derived class. 

**Parameters**: 

  * **vx** x in view coordinate 
  * **vy** y in view coordinate 


**Return**: position in PDF coordinate. 

**Reimplemented by**: [com.radaee.view.PDFViewReflow.vGetPos](com.radaee.view.PDFViewReflow#function-vgetpos)




 pass (0,0) to get position of left-top corner 


### function vSetPos

```java
public void vSetPos(
    PDFPos pos,
    int vx,
    int vy
)
```

set Position to point in view coordinate, implement in derived class. 

**Parameters**: 

  * **pos** position in PDF coordinate. 
  * **vx** x in view coordinate 
  * **vy** y in view coordinate 


**Reimplemented by**: [com.radaee.view.PDFViewCurl.vSetPos](com.radaee.view.PDFViewCurl#function-vsetpos), [com.radaee.view.PDFViewReflow.vSetPos](com.radaee.view.PDFViewReflow#function-vsetpos)




 pass (0,0) to set position to left-top corner. 


### function vGotoPage

```java
public void vGotoPage(
    int pageno
)
```


**Reimplemented by**: [com.radaee.view.PDFViewCurl.vGotoPage](com.radaee.view.PDFViewCurl#function-vgotopage), [com.radaee.view.PDFViewDual.vGotoPage](com.radaee.view.PDFViewDual#function-vgotopage), [com.radaee.view.PDFViewReflow.vGotoPage](com.radaee.view.PDFViewReflow#function-vgotopage)


### function vSetScale

```java
public void vSetScale(
    float scale,
    float fx,
    float fy
)
```

zoom operations 

**Parameters**: 

  * **scale** absolute scale value apply to View 
  * **fx** fixed point 
  * **fy** fixed point 


### function vGetScale

```java
public float vGetScale()
```

get absolute scale value between [vGetMinScale, vGetMaxScale] 

**Return**: scale value 

### function vGetMinScale

```java
public float vGetMinScale()
```


### function vGetMaxScale

```java
public float vGetMaxScale()
```


### function vRenderSync

```java
public void vRenderSync(
    PDFVPage page
)
```


### function vRenderAsync

```java
public void vRenderAsync(
    PDFVPage page
)
```

render page again, after page modified. 

**Parameters**: 

  * **page** page object obtained by [vGetPage()](com.radaee.view.PDFView#function-vgetpage)


### function vSetLock

```java
public void vSetLock(
    int lock
)
```

set locks 

**Parameters**: 

  * **lock** 0: non-lock.

 1: lock horizontal moving.

 2: lock vertical moving.

 3: lock moving.

 4: lock resize.

 5: lock zooming.


### function vGetLock

```java
public int vGetLock()
```

return lock status. 

**Return**: 0: non-lock.

 1: lock horizontal moving.

 2: lock vertical moving.

 3: lock moving.

 4: lock resize.

 5: lock zooming.

### function vSetSel

```java
public void vSetSel(
    float x1,
    float y1,
    float x2,
    float y2
)
```


### function vGetSel

```java
public String vGetSel()
```


### function vClearSel

```java
public void vClearSel()
```


### function vSetSelStatus

```java
public void vSetSelStatus(
    boolean set
)
```


### function vSetSelMarkup

```java
public boolean vSetSelMarkup(
    int type
)
```

set current selected text as text-markup annotation. 

**Parameters**: 

  * **type** 0:highlight 1:underline 2:strikeout 


**Return**: true or false 

### function vFindStart

```java
public void vFindStart(
    String key,
    boolean match_case,
    boolean whole_word
)
```


### function vFind

```java
public int vFind(
    int dir
)
```


### function vFindEnd

```java
public void vFindEnd()
```


### function vCenterPage

```java
public void vCenterPage(
    int pageno
)
```

scroll and center the page. 

**Parameters**: 

  * **pageno** 


**Reimplemented by**: [com.radaee.view.PDFViewDual.vCenterPage](com.radaee.view.PDFViewDual#function-vcenterpage)


### function vGetX

```java
public final int vGetX()
```


### function vGetY

```java
public final int vGetY()
```


### function vGetWinW

```java
public final int vGetWinW()
```


### function vGetWinH

```java
public final int vGetWinH()
```


### function vGetDocW

```java
public final int vGetDocW()
```


### function vGetDocH

```java
public final int vGetDocH()
```


### function vSetX

```java
public void vSetX(
    int x
)
```


### function vSetY

```java
public void vSetY(
    int y
)
```


## Protected Functions Documentation

### function vOnTimer

```java
protected void vOnTimer(
    Object obj
)
```


**Reimplemented by**: [com.radaee.view.PDFViewCurl.vOnTimer](com.radaee.view.PDFViewCurl#function-vontimer)


### function vFlushRange

```java
protected void vFlushRange()
```


**Reimplemented by**: [com.radaee.view.PDFViewThumb.vFlushRange](com.radaee.view.PDFViewThumb#function-vflushrange)


### function vSingleTap

```java
protected boolean vSingleTap(
    float x,
    float y
)
```


**Reimplemented by**: [com.radaee.view.PDFViewReflow.vSingleTap](com.radaee.view.PDFViewReflow#function-vsingletap), [com.radaee.view.PDFViewThumb.vSingleTap](com.radaee.view.PDFViewThumb#function-vsingletap)


### function motionNormal

```java
protected boolean motionNormal(
    MotionEvent event
)
```


**Reimplemented by**: [com.radaee.view.PDFViewCurl.motionNormal](com.radaee.view.PDFViewCurl#function-motionnormal)


### function vLayout

```java
protected void vLayout()
```

implement by derived class. 

**Reimplemented by**: [com.radaee.view.PDFViewCurl.vLayout](com.radaee.view.PDFViewCurl#function-vlayout), [com.radaee.view.PDFViewDual.vLayout](com.radaee.view.PDFViewDual#function-vlayout), [com.radaee.view.PDFViewHorz.vLayout](com.radaee.view.PDFViewHorz#function-vlayout), [com.radaee.view.PDFViewReflow.vLayout](com.radaee.view.PDFViewReflow#function-vlayout), [com.radaee.view.PDFViewThumb.vLayout](com.radaee.view.PDFViewThumb#function-vlayout), [com.radaee.view.PDFViewVert.vLayout](com.radaee.view.PDFViewVert#function-vlayout)


### function vGetPage

```java
protected int vGetPage(
    int vx,
    int vy
)
```


**Reimplemented by**: [com.radaee.view.PDFViewCurl.vGetPage](com.radaee.view.PDFViewCurl#function-vgetpage), [com.radaee.view.PDFViewDual.vGetPage](com.radaee.view.PDFViewDual#function-vgetpage), [com.radaee.view.PDFViewHorz.vGetPage](com.radaee.view.PDFViewHorz#function-vgetpage), [com.radaee.view.PDFViewReflow.vGetPage](com.radaee.view.PDFViewReflow#function-vgetpage), [com.radaee.view.PDFViewThumb.vGetPage](com.radaee.view.PDFViewThumb#function-vgetpage), [com.radaee.view.PDFViewVert.vGetPage](com.radaee.view.PDFViewVert#function-vgetpage)


### function vOnFling

```java
protected boolean vOnFling(
    float dx,
    float dy,
    float velocityX,
    float velocityY
)
```


**Reimplemented by**: [com.radaee.view.PDFViewDual.vOnFling](com.radaee.view.PDFViewDual#function-vonfling), [com.radaee.view.PDFViewReflow.vOnFling](com.radaee.view.PDFViewReflow#function-vonfling), [com.radaee.view.PDFViewThumb.vOnFling](com.radaee.view.PDFViewThumb#function-vonfling)


### function vOnMoveEnd

```java
protected void vOnMoveEnd(
    int x,
    int y
)
```


**Reimplemented by**: [com.radaee.view.PDFViewDual.vOnMoveEnd](com.radaee.view.PDFViewDual#function-vonmoveend), [com.radaee.view.PDFViewThumb.vOnMoveEnd](com.radaee.view.PDFViewThumb#function-vonmoveend)


### function vOnZoomEnd

```java
protected void vOnZoomEnd()
```


**Reimplemented by**: [com.radaee.view.PDFViewDual.vOnZoomEnd](com.radaee.view.PDFViewDual#function-vonzoomend)


### function vFindGoto

```java
protected void vFindGoto()
```


**Reimplemented by**: [com.radaee.view.PDFViewCurl.vFindGoto](com.radaee.view.PDFViewCurl#function-vfindgoto), [com.radaee.view.PDFViewReflow.vFindGoto](com.radaee.view.PDFViewReflow#function-vfindgoto)


### function finalize

```java
protected void finalize()
```


## Protected Attributes Documentation

### variable STA_NONE

```java
static final int STA_NONE = 0;
```


### variable STA_MOVING

```java
static final int STA_MOVING = 1;
```


### variable STA_ZOOM

```java
static final int STA_ZOOM = 2;
```


### variable STA_SELECT

```java
static final int STA_SELECT = 3;
```


### variable STA_CURLING

```java
static final int STA_CURLING = 4;
```


### variable m_bmp_format

```java
Config m_bmp_format = Config.ARGB_8888;
```


### variable m_doc

```java
Document m_doc = null;
```


### variable m_scroller

```java
Scroller m_scroller = null;
```


### variable m_w

```java
int m_w;
```


### variable m_h

```java
int m_h;
```


### variable m_docw

```java
int m_docw;
```


### variable m_doch

```java
int m_doch;
```


### variable m_lock

```java
int m_lock = 0;
```


### variable m_bmp

```java
Bitmap m_bmp;
```


### variable m_thread

```java
PDFVThread m_thread;
```


### variable m_finder

```java
PDFVFinder m_finder;
```


### variable m_scale

```java
float m_scale;
```


### variable m_scale_min

```java
float m_scale_min;
```


### variable m_scale_max

```java
float m_scale_max;
```


### variable m_page_gap

```java
int m_page_gap = 4;
```


### variable m_pages

```java
PDFVPage[] m_pages = null;
```


### variable m_back

```java
int m_back = 0xFFCCCCCC;
```


### variable m_status

```java
int m_status = STA_NONE;
```


### variable m_drawbmp

```java
boolean m_drawbmp = false;
```


### variable m_listener

```java
PDFViewListener m_listener = null;
```


### variable m_hand_ui

```java
Handler m_hand_ui;
```


### variable m_prange_start

```java
int m_prange_start = 0;
```


### variable m_prange_end

```java
int m_prange_end = 0;
```


### variable m_pageno

```java
int m_pageno = -1;
```


### variable m_draw_bmp

```java
BMP m_draw_bmp = new BMP();
```


### variable m_holdx

```java
float m_holdx;
```


### variable m_holdy

```java
float m_holdy;
```


### variable m_holdsx

```java
float m_holdsx;
```


### variable m_holdsy

```java
float m_holdsy;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
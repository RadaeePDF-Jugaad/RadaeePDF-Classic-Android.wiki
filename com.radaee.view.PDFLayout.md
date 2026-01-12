---
title: com.radaee.view.PDFLayout

---

# com.radaee.view.PDFLayout





Inherited by [com.radaee.view.PDFLayoutDual](com.radaee.view.PDFLayoutDual), [com.radaee.view.PDFLayoutDualV](com.radaee.view.PDFLayoutDualV), [com.radaee.view.PDFLayoutHorz](com.radaee.view.PDFLayoutHorz), [com.radaee.view.PDFLayoutVert](com.radaee.view.PDFLayoutVert)

## Public Classes

|                | Name           |
| -------------- | -------------- |
| class | **[PDFPos](com.radaee.view.PDFLayout.PDFPos)**  |
| interface | **[LayoutListener](com.radaee.view.PDFLayout.LayoutListener)** <br>call-back listener classv  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[vResize](com.radaee.view.PDFLayout#function-vresize)**(int cx, int cy)<br>invoke when resize.  |
| final void | **[vScrollAbort](com.radaee.view.PDFLayout#function-vscrollabort)**() |
| final boolean | **[vScrollCompute](com.radaee.view.PDFLayout#function-vscrollcompute)**() |
| void | **[vDraw](com.radaee.view.PDFLayout#function-vdraw)**(Canvas canvas, boolean zooming)<br>draw layout to canvas.  |
| final boolean | **[vRenderFinished](com.radaee.view.PDFLayout#function-vrenderfinished)**() |
| void | **[vRenderSync](com.radaee.view.PDFLayout#function-vrendersync)**([VPage](com.radaee.view.VPage) page) |
| void | **[vRenderAsync](com.radaee.view.PDFLayout#function-vrenderasync)**([VPage](com.radaee.view.VPage) page)<br>render page again, after page modified.  |
| abstract void | **[vLayout](com.radaee.view.PDFLayout#function-vlayout)**() |
| abstract int | **[vGetPage](com.radaee.view.PDFLayout#function-vgetpage)**(int vx, int vy) |
| final [VPage](com.radaee.view.VPage) | **[vGetPage](com.radaee.view.PDFLayout#function-vgetpage)**(int pageno) |
| [PDFPos](com.radaee.view.PDFLayout.PDFPos) | **[vGetPos](com.radaee.view.PDFLayout#function-vgetpos)**(int vx, int vy) |
| void | **[vSetPos](com.radaee.view.PDFLayout#function-vsetpos)**(int vx, int vy, [PDFPos](com.radaee.view.PDFLayout.PDFPos) pos) |
| void | **[vGotoPage](com.radaee.view.PDFLayout#function-vgotopage)**(int pageno) |
| void | **[vScrolltoPage](com.radaee.view.PDFLayout#function-vscrolltopage)**(int pageno) |
| void | **[vMoveEnd](com.radaee.view.PDFLayout#function-vmoveend)**() |
| void | **[vZoomStart](com.radaee.view.PDFLayout#function-vzoomstart)**() |
| boolean | **[vZoomEnd](com.radaee.view.PDFLayout#function-vzoomend)**() |
| void | **[vZoomConfirmed](com.radaee.view.PDFLayout#function-vzoomconfirmed)**() |
| void | **[vOpen](com.radaee.view.PDFLayout#function-vopen)**([Document](com.radaee.pdf.Document) doc, [LayoutListener](com.radaee.view.PDFLayout.LayoutListener) listener)<br>Open View.  |
| void | **[vClose](com.radaee.view.PDFLayout#function-vclose)**() |
| void | **[vSetBackColor](com.radaee.view.PDFLayout#function-vsetbackcolor)**(int color) |
| void | **[vSetPageGap](com.radaee.view.PDFLayout#function-vsetpagegap)**(int gap) |
| void | **[vSetBmpFormat](com.radaee.view.PDFLayout#function-vsetbmpformat)**(Config format) |
| final float | **[vGetZoom](com.radaee.view.PDFLayout#function-vgetzoom)**() |
| void | **[vZoomSet](com.radaee.view.PDFLayout#function-vzoomset)**(int vx, int vy, [PDFPos](com.radaee.view.PDFLayout.PDFPos) pos, float zoom) |
| void | **[vFindStart](com.radaee.view.PDFLayout#function-vfindstart)**(String key, boolean match_case, boolean whole_word) |
| void | **[vFindStart](com.radaee.view.PDFLayout#function-vfindstart)**(String key, boolean match_case, boolean whole_word, boolean skipBlank) |
| int | **[vFind](com.radaee.view.PDFLayout#function-vfind)**(int dir) |
| void | **[vFindEnd](com.radaee.view.PDFLayout#function-vfindend)**() |
| final int | **[vGetX](com.radaee.view.PDFLayout#function-vgetx)**() |
| void | **[vSetX](com.radaee.view.PDFLayout#function-vsetx)**(int x) |
| final int | **[vGetY](com.radaee.view.PDFLayout#function-vgety)**() |
| void | **[vSetY](com.radaee.view.PDFLayout#function-vsety)**(int y) |
| boolean | **[vFling](com.radaee.view.PDFLayout#function-vfling)**(int holdx, int holdy, float dx, float dy, float vx, float vy) |
| final int | **[vGetWidth](com.radaee.view.PDFLayout#function-vgetwidth)**() |
| final int | **[vGetHeight](com.radaee.view.PDFLayout#function-vgetheight)**() |
| final int | **[vGetTWidth](com.radaee.view.PDFLayout#function-vgettwidth)**() |
| final int | **[vGetTHeight](com.radaee.view.PDFLayout#function-vgettheight)**() |
| final float | **[vGetMinScale](com.radaee.view.PDFLayout#function-vgetminscale)**() |
| final float | **[vGetScale](com.radaee.view.PDFLayout#function-vgetscale)**() |
| final float | **[vGetMaxScale](com.radaee.view.PDFLayout#function-vgetmaxscale)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFLayout](com.radaee.view.PDFLayout#function-pdflayout)**(Context context) |
| void | **[vFindGoto](com.radaee.view.PDFLayout#function-vfindgoto)**() |
| void | **[vFlushCacheRange](com.radaee.view.PDFLayout#function-vflushcacherange)**() |
| void | **[vFlushRange](com.radaee.view.PDFLayout#function-vflushrange)**() |
| void | **[finalize](com.radaee.view.PDFLayout#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| Config | **[m_bmp_format](com.radaee.view.PDFLayout#variable-m-bmp-format)**  |
| Bitmap | **[m_bmp](com.radaee.view.PDFLayout#variable-m-bmp)**  |
| [Document](com.radaee.pdf.Document) | **[m_doc](com.radaee.view.PDFLayout#variable-m-doc)**  |
| [VPage](com.radaee.view.VPage)[] | **[m_pages](com.radaee.view.PDFLayout#variable-m-pages)**  |
| [VThread](com.radaee.view.VThread) | **[m_thread](com.radaee.view.PDFLayout#variable-m-thread)**  |
| [VFinder](com.radaee.view.VFinder) | **[m_finder](com.radaee.view.PDFLayout#variable-m-finder)**  |
| int | **[m_w](com.radaee.view.PDFLayout#variable-m-w)**  |
| int | **[m_h](com.radaee.view.PDFLayout#variable-m-h)**  |
| int | **[m_tw](com.radaee.view.PDFLayout#variable-m-tw)**  |
| int | **[m_th](com.radaee.view.PDFLayout#variable-m-th)**  |
| float | **[m_scale](com.radaee.view.PDFLayout#variable-m-scale)**  |
| float | **[m_scale_min](com.radaee.view.PDFLayout#variable-m-scale-min)**  |
| float | **[m_scale_max](com.radaee.view.PDFLayout#variable-m-scale-max)**  |
| float | **[m_zoom_level](com.radaee.view.PDFLayout#variable-m-zoom-level)**  |
| float | **[m_zoom_level_clip](com.radaee.view.PDFLayout#variable-m-zoom-level-clip)**  |
| int | **[m_disp_page1](com.radaee.view.PDFLayout#variable-m-disp-page1)**  |
| int | **[m_disp_page2](com.radaee.view.PDFLayout#variable-m-disp-page2)**  |
| int | **[m_cache_page1](com.radaee.view.PDFLayout#variable-m-cache-page1)**  |
| int | **[m_cache_page2](com.radaee.view.PDFLayout#variable-m-cache-page2)**  |
| int | **[m_page_gap](com.radaee.view.PDFLayout#variable-m-page-gap)**  |
| int | **[m_back_color](com.radaee.view.PDFLayout#variable-m-back-color)**  |
| float | **[m_page_maxw](com.radaee.view.PDFLayout#variable-m-page-maxw)**  |
| float | **[m_page_maxh](com.radaee.view.PDFLayout#variable-m-page-maxh)**  |
| [LayoutListener](com.radaee.view.PDFLayout.LayoutListener) | **[m_listener](com.radaee.view.PDFLayout#variable-m-listener)**  |
| Scroller | **[m_scroller](com.radaee.view.PDFLayout#variable-m-scroller)**  |
| Handler | **[m_hand_ui](com.radaee.view.PDFLayout#variable-m-hand-ui)**  |
| float[] | **[m_scales](com.radaee.view.PDFLayout#variable-m-scales)**  |
| float[] | **[m_scales_min](com.radaee.view.PDFLayout#variable-m-scales-min)**  |
| int | **[m_zoom_page0](com.radaee.view.PDFLayout#variable-m-zoom-page0)**  |
| int | **[m_zoom_page1](com.radaee.view.PDFLayout#variable-m-zoom-page1)**  |
| int | **[m_pageno](com.radaee.view.PDFLayout#variable-m-pageno)**  |

## Public Functions Documentation

### function vResize

```java
public void vResize(
    int cx,
    int cy
)
```

invoke when resize. 

**Parameters**: 

  * **cx** new width 
  * **cy** new height 


**Reimplemented by**: [com.radaee.view.PDFLayoutHorz.vResize](com.radaee.view.PDFLayoutHorz#function-vresize)


### function vScrollAbort

```java
public final void vScrollAbort()
```


### function vScrollCompute

```java
public final boolean vScrollCompute()
```


### function vDraw

```java
public void vDraw(
    Canvas canvas,
    boolean zooming
)
```

draw layout to canvas. 

**Parameters**: 

  * **canvas** canvas to draw. 
  * **zooming** zooming status. 


### function vRenderFinished

```java
public final boolean vRenderFinished()
```


### function vRenderSync

```java
public void vRenderSync(
    VPage page
)
```


### function vRenderAsync

```java
public void vRenderAsync(
    VPage page
)
```

render page again, after page modified. 

**Parameters**: 

  * **page** page object obtained by [vGetPage()](com.radaee.view.PDFLayout#function-vgetpage)


### function vLayout

```java
public abstract void vLayout()
```


**Reimplemented by**: [com.radaee.view.PDFLayoutDual.vLayout](com.radaee.view.PDFLayoutDual#function-vlayout), [com.radaee.view.PDFLayoutDualV.vLayout](com.radaee.view.PDFLayoutDualV#function-vlayout), [com.radaee.view.PDFLayoutHorz.vLayout](com.radaee.view.PDFLayoutHorz#function-vlayout), [com.radaee.view.PDFLayoutVert.vLayout](com.radaee.view.PDFLayoutVert#function-vlayout)


### function vGetPage

```java
public abstract int vGetPage(
    int vx,
    int vy
)
```


**Reimplemented by**: [com.radaee.view.PDFLayoutDual.vGetPage](com.radaee.view.PDFLayoutDual#function-vgetpage), [com.radaee.view.PDFLayoutDualV.vGetPage](com.radaee.view.PDFLayoutDualV#function-vgetpage), [com.radaee.view.PDFLayoutHorz.vGetPage](com.radaee.view.PDFLayoutHorz#function-vgetpage), [com.radaee.view.PDFLayoutVert.vGetPage](com.radaee.view.PDFLayoutVert#function-vgetpage)


### function vGetPage

```java
public final VPage vGetPage(
    int pageno
)
```


### function vGetPos

```java
public PDFPos vGetPos(
    int vx,
    int vy
)
```


### function vSetPos

```java
public void vSetPos(
    int vx,
    int vy,
    PDFPos pos
)
```


### function vGotoPage

```java
public void vGotoPage(
    int pageno
)
```


**Reimplemented by**: [com.radaee.view.PDFLayoutDual.vGotoPage](com.radaee.view.PDFLayoutDual#function-vgotopage)


### function vScrolltoPage

```java
public void vScrolltoPage(
    int pageno
)
```


**Reimplemented by**: [com.radaee.view.PDFLayoutDual.vScrolltoPage](com.radaee.view.PDFLayoutDual#function-vscrolltopage)


### function vMoveEnd

```java
public void vMoveEnd()
```


**Reimplemented by**: [com.radaee.view.PDFLayoutDual.vMoveEnd](com.radaee.view.PDFLayoutDual#function-vmoveend)


### function vZoomStart

```java
public void vZoomStart()
```


### function vZoomEnd

```java
public boolean vZoomEnd()
```


### function vZoomConfirmed

```java
public void vZoomConfirmed()
```


### function vOpen

```java
public void vOpen(
    Document doc,
    LayoutListener listener
)
```

Open View. 

**Reimplemented by**: [com.radaee.view.PDFLayoutDual.vOpen](com.radaee.view.PDFLayoutDual#function-vopen), [com.radaee.view.PDFLayoutDualV.vOpen](com.radaee.view.PDFLayoutDualV#function-vopen), [com.radaee.view.PDFLayoutHorz.vOpen](com.radaee.view.PDFLayoutHorz#function-vopen)


### function vClose

```java
public void vClose()
```


**Reimplemented by**: [com.radaee.view.PDFLayoutDual.vClose](com.radaee.view.PDFLayoutDual#function-vclose)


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


### function vSetBmpFormat

```java
public void vSetBmpFormat(
    Config format
)
```


### function vGetZoom

```java
public final float vGetZoom()
```


### function vZoomSet

```java
public void vZoomSet(
    int vx,
    int vy,
    PDFPos pos,
    float zoom
)
```


### function vFindStart

```java
public void vFindStart(
    String key,
    boolean match_case,
    boolean whole_word
)
```


### function vFindStart

```java
public void vFindStart(
    String key,
    boolean match_case,
    boolean whole_word,
    boolean skipBlank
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


### function vGetX

```java
public final int vGetX()
```


### function vSetX

```java
public void vSetX(
    int x
)
```


### function vGetY

```java
public final int vGetY()
```


### function vSetY

```java
public void vSetY(
    int y
)
```


### function vFling

```java
public boolean vFling(
    int holdx,
    int holdy,
    float dx,
    float dy,
    float vx,
    float vy
)
```


**Reimplemented by**: [com.radaee.view.PDFLayoutDual.vFling](com.radaee.view.PDFLayoutDual#function-vfling)


### function vGetWidth

```java
public final int vGetWidth()
```


**Return**: width of window 

### function vGetHeight

```java
public final int vGetHeight()
```


**Return**: height of window 

### function vGetTWidth

```java
public final int vGetTWidth()
```


**Return**: total width of document in view 

### function vGetTHeight

```java
public final int vGetTHeight()
```


**Return**: total height of document in view 

### function vGetMinScale

```java
public final float vGetMinScale()
```


### function vGetScale

```java
public final float vGetScale()
```


### function vGetMaxScale

```java
public final float vGetMaxScale()
```


## Protected Functions Documentation

### function PDFLayout

```java
protected PDFLayout(
    Context context
)
```


### function vFindGoto

```java
protected void vFindGoto()
```


**Reimplemented by**: [com.radaee.view.PDFLayoutDual.vFindGoto](com.radaee.view.PDFLayoutDual#function-vfindgoto)


### function vFlushCacheRange

```java
protected void vFlushCacheRange()
```


### function vFlushRange

```java
protected void vFlushRange()
```


**Reimplemented by**: [com.radaee.view.PDFLayoutDualV.vFlushRange](com.radaee.view.PDFLayoutDualV#function-vflushrange)


### function finalize

```java
protected void finalize()
```


## Protected Attributes Documentation

### variable m_bmp_format

```java
Config m_bmp_format = Config.ARGB_8888;
```


### variable m_bmp

```java
Bitmap m_bmp = null;
```


### variable m_doc

```java
Document m_doc = null;
```


### variable m_pages

```java
VPage[] m_pages = null;
```


### variable m_thread

```java
VThread m_thread = null;
```


### variable m_finder

```java
VFinder m_finder = null;
```


### variable m_w

```java
int m_w = 0;
```


### variable m_h

```java
int m_h = 0;
```


### variable m_tw

```java
int m_tw = 0;
```


### variable m_th

```java
int m_th = 0;
```


### variable m_scale

```java
float m_scale = 0;
```


### variable m_scale_min

```java
float m_scale_min = 1;
```


### variable m_scale_max

```java
float m_scale_max = 1;
```


### variable m_zoom_level

```java
float m_zoom_level = Global.g_layout_zoom_level;
```


### variable m_zoom_level_clip

```java
float m_zoom_level_clip = Global.g_layout_zoom_clip;
```


### variable m_disp_page1

```java
int m_disp_page1 = 0;
```


### variable m_disp_page2

```java
int m_disp_page2 = 0;
```


### variable m_cache_page1

```java
int m_cache_page1 = 0;
```


### variable m_cache_page2

```java
int m_cache_page2 = 0;
```


### variable m_page_gap

```java
int m_page_gap = 4;
```


### variable m_back_color

```java
int m_back_color = Global.g_readerview_bg_color;
```


### variable m_page_maxw

```java
float m_page_maxw;
```


### variable m_page_maxh

```java
float m_page_maxh;
```


### variable m_listener

```java
LayoutListener m_listener = null;
```


### variable m_scroller

```java
Scroller m_scroller = null;
```


### variable m_hand_ui

```java
Handler m_hand_ui;
```


### variable m_scales

```java
float[] m_scales = null;
```


### variable m_scales_min

```java
float[] m_scales_min = null;
```


### variable m_zoom_page0

```java
int m_zoom_page0;
```


### variable m_zoom_page1

```java
int m_zoom_page1;
```


### variable m_pageno

```java
int m_pageno = -1;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
---
title: com.radaee.view.PDFLayoutDual

---

# com.radaee.view.PDFLayoutDual





Inherits from [com.radaee.view.PDFLayout](com.radaee.view.PDFLayout)

## Protected Classes

|                | Name           |
| -------------- | -------------- |
| class | **[PDFCell](com.radaee.view.PDFLayoutDual.PDFCell)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFLayoutDual](com.radaee.view.PDFLayoutDual#function-pdflayoutdual)**(Context context) |
| void | **[vOpen](com.radaee.view.PDFLayoutDual#function-vopen)**([Document](com.radaee.pdf.Document) doc, [LayoutListener](com.radaee.view.PDFLayout.LayoutListener) listener)<br>Open View.  |
| boolean | **[vFling](com.radaee.view.PDFLayoutDual#function-vfling)**(int holdx, int holdy, float dx, float dy, float vx, float vy) |
| void | **[vLayout](com.radaee.view.PDFLayoutDual#function-vlayout)**() |
| void | **[vClose](com.radaee.view.PDFLayoutDual#function-vclose)**() |
| int | **[vGetPage](com.radaee.view.PDFLayoutDual#function-vgetpage)**(int vx, int vy) |
| void | **[vMoveEnd](com.radaee.view.PDFLayoutDual#function-vmoveend)**() |
| void | **[vGotoPage](com.radaee.view.PDFLayoutDual#function-vgotopage)**(int pageno) |
| void | **[vScrolltoPage](com.radaee.view.PDFLayoutDual#function-vscrolltopage)**(int pageno) |
| void | **[vSetLayoutPara](com.radaee.view.PDFLayoutDual#function-vsetlayoutpara)**(boolean[] verts, boolean[] horzs, boolean rtol, boolean pages_align_top) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[do_scroll](com.radaee.view.PDFLayoutDual#function-do-scroll)**(int x, int y, int dx, int dy) |
| int | **[vGetCell](com.radaee.view.PDFLayoutDual#function-vgetcell)**(int vx) |
| void | **[vFindGoto](com.radaee.view.PDFLayoutDual#function-vfindgoto)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [PDFCell](com.radaee.view.PDFLayoutDual.PDFCell)[] | **[m_cells](com.radaee.view.PDFLayoutDual#variable-m-cells)**  |

## Additional inherited members

**Public Classes inherited from [com.radaee.view.PDFLayout](com.radaee.view.PDFLayout)**

|                | Name           |
| -------------- | -------------- |
| class | **[PDFPos](com.radaee.view.PDFLayout.PDFPos)**  |
| interface | **[LayoutListener](com.radaee.view.PDFLayout.LayoutListener)** <br>call-back listener classv  |

**Public Functions inherited from [com.radaee.view.PDFLayout](com.radaee.view.PDFLayout)**

|                | Name           |
| -------------- | -------------- |
| void | **[vResize](com.radaee.view.PDFLayout#function-vresize)**(int cx, int cy)<br>invoke when resize.  |
| final void | **[vScrollAbort](com.radaee.view.PDFLayout#function-vscrollabort)**() |
| final boolean | **[vScrollCompute](com.radaee.view.PDFLayout#function-vscrollcompute)**() |
| void | **[vDraw](com.radaee.view.PDFLayout#function-vdraw)**(Canvas canvas, boolean zooming)<br>draw layout to canvas.  |
| final boolean | **[vRenderFinished](com.radaee.view.PDFLayout#function-vrenderfinished)**() |
| void | **[vRenderSync](com.radaee.view.PDFLayout#function-vrendersync)**([VPage](com.radaee.view.VPage) page) |
| void | **[vRenderAsync](com.radaee.view.PDFLayout#function-vrenderasync)**([VPage](com.radaee.view.VPage) page)<br>render page again, after page modified.  |
| [PDFPos](com.radaee.view.PDFLayout.PDFPos) | **[vGetPos](com.radaee.view.PDFLayout#function-vgetpos)**(int vx, int vy) |
| void | **[vSetPos](com.radaee.view.PDFLayout#function-vsetpos)**(int vx, int vy, [PDFPos](com.radaee.view.PDFLayout.PDFPos) pos) |
| void | **[vZoomStart](com.radaee.view.PDFLayout#function-vzoomstart)**() |
| boolean | **[vZoomEnd](com.radaee.view.PDFLayout#function-vzoomend)**() |
| void | **[vZoomConfirmed](com.radaee.view.PDFLayout#function-vzoomconfirmed)**() |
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
| final int | **[vGetWidth](com.radaee.view.PDFLayout#function-vgetwidth)**() |
| final int | **[vGetHeight](com.radaee.view.PDFLayout#function-vgetheight)**() |
| final int | **[vGetTWidth](com.radaee.view.PDFLayout#function-vgettwidth)**() |
| final int | **[vGetTHeight](com.radaee.view.PDFLayout#function-vgettheight)**() |
| final float | **[vGetMinScale](com.radaee.view.PDFLayout#function-vgetminscale)**() |
| final float | **[vGetScale](com.radaee.view.PDFLayout#function-vgetscale)**() |
| final float | **[vGetMaxScale](com.radaee.view.PDFLayout#function-vgetmaxscale)**() |

**Protected Functions inherited from [com.radaee.view.PDFLayout](com.radaee.view.PDFLayout)**

|                | Name           |
| -------------- | -------------- |
| | **[PDFLayout](com.radaee.view.PDFLayout#function-pdflayout)**(Context context) |
| void | **[vFlushCacheRange](com.radaee.view.PDFLayout#function-vflushcacherange)**() |
| void | **[vFlushRange](com.radaee.view.PDFLayout#function-vflushrange)**() |
| void | **[finalize](com.radaee.view.PDFLayout#function-finalize)**() |

**Protected Attributes inherited from [com.radaee.view.PDFLayout](com.radaee.view.PDFLayout)**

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

### function PDFLayoutDual

```java
public PDFLayoutDual(
    Context context
)
```


### function vOpen

```java
public void vOpen(
    Document doc,
    LayoutListener listener
)
```

Open View. 

**Reimplements**: [com.radaee.view.PDFLayout.vOpen](com.radaee.view.PDFLayout#function-vopen)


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


**Reimplements**: [com.radaee.view.PDFLayout.vFling](com.radaee.view.PDFLayout#function-vfling)


### function vLayout

```java
public void vLayout()
```


**Reimplements**: [com.radaee.view.PDFLayout.vLayout](com.radaee.view.PDFLayout#function-vlayout)


### function vClose

```java
public void vClose()
```


**Reimplements**: [com.radaee.view.PDFLayout.vClose](com.radaee.view.PDFLayout#function-vclose)


### function vGetPage

```java
public int vGetPage(
    int vx,
    int vy
)
```


**Reimplements**: [com.radaee.view.PDFLayout.vGetPage](com.radaee.view.PDFLayout#function-vgetpage)


### function vMoveEnd

```java
public void vMoveEnd()
```


**Reimplements**: [com.radaee.view.PDFLayout.vMoveEnd](com.radaee.view.PDFLayout#function-vmoveend)


### function vGotoPage

```java
public void vGotoPage(
    int pageno
)
```


**Reimplements**: [com.radaee.view.PDFLayout.vGotoPage](com.radaee.view.PDFLayout#function-vgotopage)


### function vScrolltoPage

```java
public void vScrolltoPage(
    int pageno
)
```


**Reimplements**: [com.radaee.view.PDFLayout.vScrolltoPage](com.radaee.view.PDFLayout#function-vscrolltopage)


### function vSetLayoutPara

```java
public void vSetLayoutPara(
    boolean[] verts,
    boolean[] horzs,
    boolean rtol,
    boolean pages_align_top
)
```


## Protected Functions Documentation

### function do_scroll

```java
protected void do_scroll(
    int x,
    int y,
    int dx,
    int dy
)
```


### function vGetCell

```java
protected int vGetCell(
    int vx
)
```


### function vFindGoto

```java
protected void vFindGoto()
```


**Reimplements**: [com.radaee.view.PDFLayout.vFindGoto](com.radaee.view.PDFLayout#function-vfindgoto)


## Protected Attributes Documentation

### variable m_cells

```java
PDFCell[] m_cells;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
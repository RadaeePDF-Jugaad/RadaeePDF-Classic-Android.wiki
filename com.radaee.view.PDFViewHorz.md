---
title: com.radaee.view.PDFViewHorz

---

# com.radaee.view.PDFViewHorz





Inherits from [com.radaee.view.PDFView](com.radaee.view.PDFView)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFViewHorz](com.radaee.view.PDFViewHorz#function-pdfviewhorz)**(Context context) |
| void | **[vSetDirection](com.radaee.view.PDFViewHorz#function-vsetdirection)**(boolean rtol) |
| void | **[vOpen](com.radaee.view.PDFViewHorz#function-vopen)**([Document](com.radaee.pdf.Document) doc, int page_gap, int back_color, [PDFViewListener](com.radaee.view.PDFView.PDFViewListener) listener) |
| void | **[vResize](com.radaee.view.PDFViewHorz#function-vresize)**(int w, int h) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[vLayout](com.radaee.view.PDFViewHorz#function-vlayout)**()<br>implement by derived class.  |
| int | **[vGetPage](com.radaee.view.PDFViewHorz#function-vgetpage)**(int vx, int vy) |

## Additional inherited members

**Public Classes inherited from [com.radaee.view.PDFView](com.radaee.view.PDFView)**

|                | Name           |
| -------------- | -------------- |
| interface | **[PDFViewListener](com.radaee.view.PDFView.PDFViewListener)** <br>call-back listener class  |
| class | **[PDFPos](com.radaee.view.PDFView.PDFPos)**  |

**Public Functions inherited from [com.radaee.view.PDFView](com.radaee.view.PDFView)**

|                | Name           |
| -------------- | -------------- |
| | **[PDFView](com.radaee.view.PDFView#function-pdfview)**(Context context) |
| void | **[vSetBackColor](com.radaee.view.PDFView#function-vsetbackcolor)**(int color) |
| void | **[vSetPageGap](com.radaee.view.PDFView#function-vsetpagegap)**(int gap) |
| boolean | **[vMovingFinished](com.radaee.view.PDFView#function-vmovingfinished)**() |
| void | **[vComputeScroll](com.radaee.view.PDFView#function-vcomputescroll)**() |
| void | **[vDraw](com.radaee.view.PDFView#function-vdraw)**(Canvas canvas) |
| void | **[vSetBmpFormat](com.radaee.view.PDFView#function-vsetbmpformat)**(Config format) |
| void | **[vClose](com.radaee.view.PDFView#function-vclose)**() |
| boolean | **[vTouchEvent](com.radaee.view.PDFView#function-vtouchevent)**(MotionEvent event) |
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

**Protected Functions inherited from [com.radaee.view.PDFView](com.radaee.view.PDFView)**

|                | Name           |
| -------------- | -------------- |
| void | **[vOnTimer](com.radaee.view.PDFView#function-vontimer)**(Object obj) |
| void | **[vFlushRange](com.radaee.view.PDFView#function-vflushrange)**() |
| boolean | **[vSingleTap](com.radaee.view.PDFView#function-vsingletap)**(float x, float y) |
| boolean | **[motionNormal](com.radaee.view.PDFView#function-motionnormal)**(MotionEvent event) |
| boolean | **[vOnFling](com.radaee.view.PDFView#function-vonfling)**(float dx, float dy, float velocityX, float velocityY) |
| void | **[vOnMoveEnd](com.radaee.view.PDFView#function-vonmoveend)**(int x, int y) |
| void | **[vOnZoomEnd](com.radaee.view.PDFView#function-vonzoomend)**() |
| void | **[vFindGoto](com.radaee.view.PDFView#function-vfindgoto)**() |
| void | **[finalize](com.radaee.view.PDFView#function-finalize)**() |

**Protected Attributes inherited from [com.radaee.view.PDFView](com.radaee.view.PDFView)**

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

### function PDFViewHorz

```java
public PDFViewHorz(
    Context context
)
```


### function vSetDirection

```java
public void vSetDirection(
    boolean rtol
)
```


### function vOpen

```java
public void vOpen(
    Document doc,
    int page_gap,
    int back_color,
    PDFViewListener listener
)
```


**Reimplements**: [com.radaee.view.PDFView.vOpen](com.radaee.view.PDFView#function-vopen)


### function vResize

```java
public void vResize(
    int w,
    int h
)
```


**Reimplements**: [com.radaee.view.PDFView.vResize](com.radaee.view.PDFView#function-vresize)


## Protected Functions Documentation

### function vLayout

```java
protected void vLayout()
```

implement by derived class. 

**Reimplements**: [com.radaee.view.PDFView.vLayout](com.radaee.view.PDFView#function-vlayout)


### function vGetPage

```java
protected int vGetPage(
    int vx,
    int vy
)
```


**Reimplements**: [com.radaee.view.PDFView.vGetPage](com.radaee.view.PDFView#function-vgetpage)


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
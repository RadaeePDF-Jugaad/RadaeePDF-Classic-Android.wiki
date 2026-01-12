---
title: com.radaee.view.GLLayout

---

# com.radaee.view.GLLayout





Inherited by [com.radaee.view.GLLayoutCurl](com.radaee.view.GLLayoutCurl), [com.radaee.view.GLLayoutDual](com.radaee.view.GLLayoutDual), [com.radaee.view.GLLayoutDualV](com.radaee.view.GLLayoutDualV), [com.radaee.view.GLLayoutHorz](com.radaee.view.GLLayoutHorz), [com.radaee.view.GLLayoutReflow](com.radaee.view.GLLayoutReflow), [com.radaee.view.GLLayoutVert](com.radaee.view.GLLayoutVert)

## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[GLListener](com.radaee.view.GLLayout.GLListener)** <br>call-back listener classv  |
| class | **[PDFPos](com.radaee.view.GLLayout.PDFPos)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[vOpen](com.radaee.view.GLLayout#function-vopen)**([Document](com.radaee.pdf.Document) doc, [GLListener](com.radaee.view.GLLayout.GLListener) listener, int page_gap) |
| void | **[gl_surface_create](com.radaee.view.GLLayout#function-gl-surface-create)**(GL10 gl10) |
| void | **[gl_surface_destroy](com.radaee.view.GLLayout#function-gl-surface-destroy)**(GL10 gl10) |
| void | **[gl_close](com.radaee.view.GLLayout#function-gl-close)**(GL10 gl10) |
| final boolean | **[gl_is_scroll_finished](com.radaee.view.GLLayout#function-gl-is-scroll-finished)**() |
| void | **[gl_fill_color](com.radaee.view.GLLayout#function-gl-fill-color)**(GL10 gl10, int left, int top, int right, int bottom, float r, float g, float b) |
| void | **[gl_draw](com.radaee.view.GLLayout#function-gl-draw)**(GL10 gl10) |
| void | **[gl_sync](com.radaee.view.GLLayout#function-gl-sync)**() |
| final [GLPage](com.radaee.view.GLPage) | **[vGetPage](com.radaee.view.GLLayout#function-vgetpage)**(int pageno) |
| abstract int | **[vGetPage](com.radaee.view.GLLayout#function-vgetpage)**(int vx, int vy) |
| abstract void | **[gl_layout](com.radaee.view.GLLayout#function-gl-layout)**(float scale, boolean zoom) |
| void | **[vSetPos](com.radaee.view.GLLayout#function-vsetpos)**(int vx, int vy, [PDFPos](com.radaee.view.GLLayout.PDFPos) pos) |
| [PDFPos](com.radaee.view.GLLayout.PDFPos) | **[vGetPos](com.radaee.view.GLLayout#function-vgetpos)**(int vx, int vy) |
| void | **[gl_reset](com.radaee.view.GLLayout#function-gl-reset)**(GL10 gl10) |
| void | **[gl_resize](com.radaee.view.GLLayout#function-gl-resize)**(int cx, int cy)<br>invoke when resize.  |
| final void | **[gl_abort_scroll](com.radaee.view.GLLayout#function-gl-abort-scroll)**() |
| boolean | **[gl_fling](com.radaee.view.GLLayout#function-gl-fling)**(int holdx, int holdy, float dx, float dy, float vx, float vy) |
| void | **[gl_down](com.radaee.view.GLLayout#function-gl-down)**(int x, int y) |
| void | **[gl_move](com.radaee.view.GLLayout#function-gl-move)**(int x, int y) |
| void | **[gl_move_end](com.radaee.view.GLLayout#function-gl-move-end)**() |
| int | **[gl_click](com.radaee.view.GLLayout#function-gl-click)**(int x, int y) |
| boolean | **[vSupportZoom](com.radaee.view.GLLayout#function-vsupportzoom)**() |
| final int | **[vGetX](com.radaee.view.GLLayout#function-vgetx)**() |
| void | **[vSetX](com.radaee.view.GLLayout#function-vsetx)**(int x) |
| final int | **[vGetY](com.radaee.view.GLLayout#function-vgety)**() |
| void | **[vSetY](com.radaee.view.GLLayout#function-vsety)**(int y) |
| final float | **[vGetZoom](com.radaee.view.GLLayout#function-vgetzoom)**() |
| final void | **[gl_zoom_set](com.radaee.view.GLLayout#function-gl-zoom-set)**(float zoom) |
| void | **[gl_zoom_set_pos](com.radaee.view.GLLayout#function-gl-zoom-set-pos)**(int vx, int vy, [PDFPos](com.radaee.view.GLLayout.PDFPos) pos) |
| void | **[gl_zoom_start](com.radaee.view.GLLayout#function-gl-zoom-start)**(GL10 gl10) |
| void | **[gl_zoom_confirm](com.radaee.view.GLLayout#function-gl-zoom-confirm)**(GL10 gl10) |
| void | **[gl_render](com.radaee.view.GLLayout#function-gl-render)**([GLPage](com.radaee.view.GLPage) page)<br>render page again, after page modified.  |
| void | **[gl_render](com.radaee.view.GLLayout#function-gl-render)**([GLPage](com.radaee.view.GLPage) page, float[] pdf_rect)<br>render page again for a dirty bounding box, after page modified.  |
| void | **[vGotoPage](com.radaee.view.GLLayout#function-vgotopage)**(int pageno) |
| void | **[vScrolltoPage](com.radaee.view.GLLayout#function-vscrolltopage)**(int pageno) |
| void | **[vFindStart](com.radaee.view.GLLayout#function-vfindstart)**(String key, boolean match_case, boolean whole_word) |
| int | **[vFind](com.radaee.view.GLLayout#function-vfind)**(int dir) |
| void | **[vFindEnd](com.radaee.view.GLLayout#function-vfindend)**() |
| boolean | **[vCanSave](com.radaee.view.GLLayout#function-vcansave)**() |
| void | **[vFindDraw](com.radaee.view.GLLayout#function-vfinddraw)**(Canvas canvas) |
| final boolean | **[vHasFind](com.radaee.view.GLLayout#function-vhasfind)**() |
| final void | **[vClear](com.radaee.view.GLLayout#function-vclear)**(GL10 gl10, int color) |
| final boolean | **[vRenderFinished](com.radaee.view.GLLayout#function-vrenderfinished)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[GLLayout](com.radaee.view.GLLayout#function-gllayout)**(Context context) |
| void | **[gl_flush_range](com.radaee.view.GLLayout#function-gl-flush-range)**(GL10 gl10) |
| void | **[vFindGoto](com.radaee.view.GLLayout#function-vfindgoto)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| float | **[m_max_zoom](com.radaee.view.GLLayout#variable-m-max-zoom)**  |
| Context | **[m_ctx](com.radaee.view.GLLayout#variable-m-ctx)**  |
| Scroller | **[m_scroller](com.radaee.view.GLLayout#variable-m-scroller)**  |
| [GLPage](com.radaee.view.GLPage)[] | **[m_pages](com.radaee.view.GLLayout#variable-m-pages)**  |
| int | **[m_page_gap](com.radaee.view.GLLayout#variable-m-page-gap)**  |
| int | **[m_page_cnt](com.radaee.view.GLLayout#variable-m-page-cnt)**  |
| [Document](com.radaee.pdf.Document) | **[m_doc](com.radaee.view.GLLayout#variable-m-doc)**  |
| [VFinder](com.radaee.view.VFinder) | **[m_finder](com.radaee.view.GLLayout#variable-m-finder)**  |
| [GLListener](com.radaee.view.GLLayout.GLListener) | **[m_listener](com.radaee.view.GLLayout#variable-m-listener)**  |
| [GLThread](com.radaee.view.GLThread) | **[m_thread](com.radaee.view.GLLayout#variable-m-thread)**  |
| int | **[m_pageno1](com.radaee.view.GLLayout#variable-m-pageno1)**  |
| int | **[m_pageno2](com.radaee.view.GLLayout#variable-m-pageno2)**  |
| float | **[m_scale](com.radaee.view.GLLayout#variable-m-scale)**  |
| float | **[m_scale_min](com.radaee.view.GLLayout#variable-m-scale-min)**  |
| int | **[m_layw](com.radaee.view.GLLayout#variable-m-layw)**  |
| int | **[m_layh](com.radaee.view.GLLayout#variable-m-layh)**  |
| int | **[m_vw](com.radaee.view.GLLayout#variable-m-vw)**  |
| int | **[m_vh](com.radaee.view.GLLayout#variable-m-vh)**  |
| int | **[m_def_text](com.radaee.view.GLLayout#variable-m-def-text)**  |

## Public Functions Documentation

### function vOpen

```java
public void vOpen(
    Document doc,
    GLListener listener,
    int page_gap
)
```


### function gl_surface_create

```java
public void gl_surface_create(
    GL10 gl10
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutReflow.gl_surface_create](com.radaee.view.GLLayoutReflow#function-gl-surface-create)


### function gl_surface_destroy

```java
public void gl_surface_destroy(
    GL10 gl10
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.gl_surface_destroy](com.radaee.view.GLLayoutCurl#function-gl-surface-destroy), [com.radaee.view.GLLayoutReflow.gl_surface_destroy](com.radaee.view.GLLayoutReflow#function-gl-surface-destroy)


### function gl_close

```java
public void gl_close(
    GL10 gl10
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.gl_close](com.radaee.view.GLLayoutCurl#function-gl-close), [com.radaee.view.GLLayoutReflow.gl_close](com.radaee.view.GLLayoutReflow#function-gl-close)


### function gl_is_scroll_finished

```java
public final boolean gl_is_scroll_finished()
```


### function gl_fill_color

```java
public void gl_fill_color(
    GL10 gl10,
    int left,
    int top,
    int right,
    int bottom,
    float r,
    float g,
    float b
)
```


### function gl_draw

```java
public void gl_draw(
    GL10 gl10
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.gl_draw](com.radaee.view.GLLayoutCurl#function-gl-draw), [com.radaee.view.GLLayoutDual.gl_draw](com.radaee.view.GLLayoutDual#function-gl-draw), [com.radaee.view.GLLayoutReflow.gl_draw](com.radaee.view.GLLayoutReflow#function-gl-draw)


### function gl_sync

```java
public void gl_sync()
```


### function vGetPage

```java
public final GLPage vGetPage(
    int pageno
)
```


### function vGetPage

```java
public abstract int vGetPage(
    int vx,
    int vy
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.vGetPage](com.radaee.view.GLLayoutCurl#function-vgetpage), [com.radaee.view.GLLayoutDual.vGetPage](com.radaee.view.GLLayoutDual#function-vgetpage), [com.radaee.view.GLLayoutDualV.vGetPage](com.radaee.view.GLLayoutDualV#function-vgetpage), [com.radaee.view.GLLayoutHorz.vGetPage](com.radaee.view.GLLayoutHorz#function-vgetpage), [com.radaee.view.GLLayoutReflow.vGetPage](com.radaee.view.GLLayoutReflow#function-vgetpage), [com.radaee.view.GLLayoutVert.vGetPage](com.radaee.view.GLLayoutVert#function-vgetpage)


### function gl_layout

```java
public abstract void gl_layout(
    float scale,
    boolean zoom
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.gl_layout](com.radaee.view.GLLayoutCurl#function-gl-layout), [com.radaee.view.GLLayoutDual.gl_layout](com.radaee.view.GLLayoutDual#function-gl-layout), [com.radaee.view.GLLayoutDualV.gl_layout](com.radaee.view.GLLayoutDualV#function-gl-layout), [com.radaee.view.GLLayoutHorz.gl_layout](com.radaee.view.GLLayoutHorz#function-gl-layout), [com.radaee.view.GLLayoutReflow.gl_layout](com.radaee.view.GLLayoutReflow#function-gl-layout), [com.radaee.view.GLLayoutVert.gl_layout](com.radaee.view.GLLayoutVert#function-gl-layout)


### function vSetPos

```java
public void vSetPos(
    int vx,
    int vy,
    PDFPos pos
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.vSetPos](com.radaee.view.GLLayoutCurl#function-vsetpos), [com.radaee.view.GLLayoutReflow.vSetPos](com.radaee.view.GLLayoutReflow#function-vsetpos)


### function vGetPos

```java
public PDFPos vGetPos(
    int vx,
    int vy
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.vGetPos](com.radaee.view.GLLayoutCurl#function-vgetpos), [com.radaee.view.GLLayoutReflow.vGetPos](com.radaee.view.GLLayoutReflow#function-vgetpos)


### function gl_reset

```java
public void gl_reset(
    GL10 gl10
)
```


### function gl_resize

```java
public void gl_resize(
    int cx,
    int cy
)
```

invoke when resize. 

**Parameters**: 

  * **cx** new width 
  * **cy** new height 


### function gl_abort_scroll

```java
public final void gl_abort_scroll()
```


### function gl_fling

```java
public boolean gl_fling(
    int holdx,
    int holdy,
    float dx,
    float dy,
    float vx,
    float vy
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.gl_fling](com.radaee.view.GLLayoutCurl#function-gl-fling), [com.radaee.view.GLLayoutDual.gl_fling](com.radaee.view.GLLayoutDual#function-gl-fling)


### function gl_down

```java
public void gl_down(
    int x,
    int y
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.gl_down](com.radaee.view.GLLayoutCurl#function-gl-down)


### function gl_move

```java
public void gl_move(
    int x,
    int y
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.gl_move](com.radaee.view.GLLayoutCurl#function-gl-move)


### function gl_move_end

```java
public void gl_move_end()
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.gl_move_end](com.radaee.view.GLLayoutCurl#function-gl-move-end), [com.radaee.view.GLLayoutDual.gl_move_end](com.radaee.view.GLLayoutDual#function-gl-move-end)


### function gl_click

```java
public int gl_click(
    int x,
    int y
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.gl_click](com.radaee.view.GLLayoutCurl#function-gl-click), [com.radaee.view.GLLayoutReflow.gl_click](com.radaee.view.GLLayoutReflow#function-gl-click)


### function vSupportZoom

```java
public boolean vSupportZoom()
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.vSupportZoom](com.radaee.view.GLLayoutCurl#function-vsupportzoom), [com.radaee.view.GLLayoutReflow.vSupportZoom](com.radaee.view.GLLayoutReflow#function-vsupportzoom)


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


### function vGetZoom

```java
public final float vGetZoom()
```


### function gl_zoom_set

```java
public final void gl_zoom_set(
    float zoom
)
```


### function gl_zoom_set_pos

```java
public void gl_zoom_set_pos(
    int vx,
    int vy,
    PDFPos pos
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutDual.gl_zoom_set_pos](com.radaee.view.GLLayoutDual#function-gl-zoom-set-pos)


### function gl_zoom_start

```java
public void gl_zoom_start(
    GL10 gl10
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutReflow.gl_zoom_start](com.radaee.view.GLLayoutReflow#function-gl-zoom-start)


### function gl_zoom_confirm

```java
public void gl_zoom_confirm(
    GL10 gl10
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutDual.gl_zoom_confirm](com.radaee.view.GLLayoutDual#function-gl-zoom-confirm), [com.radaee.view.GLLayoutReflow.gl_zoom_confirm](com.radaee.view.GLLayoutReflow#function-gl-zoom-confirm)


### function gl_render

```java
public void gl_render(
    GLPage page
)
```

render page again, after page modified. 

**Parameters**: 

  * **page** page object obtained by [vGetPage()](com.radaee.view.GLLayout#function-vgetpage)


### function gl_render

```java
public void gl_render(
    GLPage page,
    float[] pdf_rect
)
```

render page again for a dirty bounding box, after page modified. 

**Parameters**: 

  * **page** page object obtained by [vGetPage()](com.radaee.view.GLLayout#function-vgetpage)
  * **pdf_rect** dirty bounding box, must 4 elements as [left, top, right, bottom] 


### function vGotoPage

```java
public void vGotoPage(
    int pageno
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.vGotoPage](com.radaee.view.GLLayoutCurl#function-vgotopage), [com.radaee.view.GLLayoutDual.vGotoPage](com.radaee.view.GLLayoutDual#function-vgotopage), [com.radaee.view.GLLayoutReflow.vGotoPage](com.radaee.view.GLLayoutReflow#function-vgotopage)


### function vScrolltoPage

```java
public void vScrolltoPage(
    int pageno
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutCurl.vScrolltoPage](com.radaee.view.GLLayoutCurl#function-vscrolltopage), [com.radaee.view.GLLayoutDual.vScrolltoPage](com.radaee.view.GLLayoutDual#function-vscrolltopage), [com.radaee.view.GLLayoutReflow.vScrolltoPage](com.radaee.view.GLLayoutReflow#function-vscrolltopage)


### function vFindStart

```java
public void vFindStart(
    String key,
    boolean match_case,
    boolean whole_word
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutReflow.vFindStart](com.radaee.view.GLLayoutReflow#function-vfindstart)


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


### function vCanSave

```java
public boolean vCanSave()
```


**Reimplemented by**: [com.radaee.view.GLLayoutReflow.vCanSave](com.radaee.view.GLLayoutReflow#function-vcansave)


### function vFindDraw

```java
public void vFindDraw(
    Canvas canvas
)
```


### function vHasFind

```java
public final boolean vHasFind()
```


### function vClear

```java
public final void vClear(
    GL10 gl10,
    int color
)
```


### function vRenderFinished

```java
public final boolean vRenderFinished()
```


## Protected Functions Documentation

### function GLLayout

```java
protected GLLayout(
    Context context
)
```


### function gl_flush_range

```java
protected void gl_flush_range(
    GL10 gl10
)
```


**Reimplemented by**: [com.radaee.view.GLLayoutDual.gl_flush_range](com.radaee.view.GLLayoutDual#function-gl-flush-range), [com.radaee.view.GLLayoutDualV.gl_flush_range](com.radaee.view.GLLayoutDualV#function-gl-flush-range)


### function vFindGoto

```java
protected void vFindGoto()
```


## Protected Attributes Documentation

### variable m_max_zoom

```java
static float m_max_zoom = Global.g_layout_zoom_level;
```


### variable m_ctx

```java
Context m_ctx;
```


### variable m_scroller

```java
Scroller m_scroller;
```


### variable m_pages

```java
GLPage[] m_pages;
```


### variable m_page_gap

```java
int m_page_gap;
```


### variable m_page_cnt

```java
int m_page_cnt;
```


### variable m_doc

```java
Document m_doc;
```


### variable m_finder

```java
VFinder m_finder;
```


### variable m_listener

```java
GLListener m_listener;
```


### variable m_thread

```java
GLThread m_thread;
```


### variable m_pageno1

```java
int m_pageno1;
```


### variable m_pageno2

```java
int m_pageno2;
```


### variable m_scale

```java
float m_scale;
```


### variable m_scale_min

```java
float m_scale_min;
```


### variable m_layw

```java
int m_layw;
```


### variable m_layh

```java
int m_layh;
```


### variable m_vw

```java
int m_vw;
```


### variable m_vh

```java
int m_vh;
```


### variable m_def_text

```java
int m_def_text;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
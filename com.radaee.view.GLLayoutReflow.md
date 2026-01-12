---
title: com.radaee.view.GLLayoutReflow

---

# com.radaee.view.GLLayoutReflow





Inherits from [com.radaee.view.GLLayout](com.radaee.view.GLLayout)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GLLayoutReflow](com.radaee.view.GLLayoutReflow#function-gllayoutreflow)**(Context context) |
| int | **[vGetPage](com.radaee.view.GLLayoutReflow#function-vgetpage)**(int vx, int vy) |
| void | **[gl_layout](com.radaee.view.GLLayoutReflow#function-gl-layout)**(float scale, boolean zoom) |
| [PDFPos](com.radaee.view.GLLayout.PDFPos) | **[vGetPos](com.radaee.view.GLLayoutReflow#function-vgetpos)**(int vx, int vy) |
| void | **[vSetPos](com.radaee.view.GLLayoutReflow#function-vsetpos)**(int vx, int vy, [PDFPos](com.radaee.view.GLLayout.PDFPos) pos) |
| void | **[vGotoPage](com.radaee.view.GLLayoutReflow#function-vgotopage)**(int pageno) |
| void | **[vScrolltoPage](com.radaee.view.GLLayoutReflow#function-vscrolltopage)**(int pageno) |
| boolean | **[vSupportZoom](com.radaee.view.GLLayoutReflow#function-vsupportzoom)**() |
| void | **[gl_draw](com.radaee.view.GLLayoutReflow#function-gl-draw)**(GL10 gl10) |
| void | **[gl_close](com.radaee.view.GLLayoutReflow#function-gl-close)**(GL10 gl10) |
| int | **[gl_click](com.radaee.view.GLLayoutReflow#function-gl-click)**(int x, int y) |
| boolean | **[vCanSave](com.radaee.view.GLLayoutReflow#function-vcansave)**() |
| void | **[vFindStart](com.radaee.view.GLLayoutReflow#function-vfindstart)**(String key, boolean match_case, boolean whole_word) |
| void | **[gl_zoom_start](com.radaee.view.GLLayoutReflow#function-gl-zoom-start)**(GL10 gl10) |
| void | **[gl_zoom_confirm](com.radaee.view.GLLayoutReflow#function-gl-zoom-confirm)**(GL10 gl10) |
| void | **[gl_surface_create](com.radaee.view.GLLayoutReflow#function-gl-surface-create)**(GL10 gl10) |
| void | **[gl_surface_destroy](com.radaee.view.GLLayoutReflow#function-gl-surface-destroy)**(GL10 gl10) |

## Additional inherited members

**Public Classes inherited from [com.radaee.view.GLLayout](com.radaee.view.GLLayout)**

|                | Name           |
| -------------- | -------------- |
| interface | **[GLListener](com.radaee.view.GLLayout.GLListener)** <br>call-back listener classv  |
| class | **[PDFPos](com.radaee.view.GLLayout.PDFPos)**  |

**Public Functions inherited from [com.radaee.view.GLLayout](com.radaee.view.GLLayout)**

|                | Name           |
| -------------- | -------------- |
| void | **[vOpen](com.radaee.view.GLLayout#function-vopen)**([Document](com.radaee.pdf.Document) doc, [GLListener](com.radaee.view.GLLayout.GLListener) listener, int page_gap) |
| final boolean | **[gl_is_scroll_finished](com.radaee.view.GLLayout#function-gl-is-scroll-finished)**() |
| void | **[gl_fill_color](com.radaee.view.GLLayout#function-gl-fill-color)**(GL10 gl10, int left, int top, int right, int bottom, float r, float g, float b) |
| void | **[gl_sync](com.radaee.view.GLLayout#function-gl-sync)**() |
| void | **[gl_reset](com.radaee.view.GLLayout#function-gl-reset)**(GL10 gl10) |
| void | **[gl_resize](com.radaee.view.GLLayout#function-gl-resize)**(int cx, int cy)<br>invoke when resize.  |
| final void | **[gl_abort_scroll](com.radaee.view.GLLayout#function-gl-abort-scroll)**() |
| boolean | **[gl_fling](com.radaee.view.GLLayout#function-gl-fling)**(int holdx, int holdy, float dx, float dy, float vx, float vy) |
| void | **[gl_down](com.radaee.view.GLLayout#function-gl-down)**(int x, int y) |
| void | **[gl_move](com.radaee.view.GLLayout#function-gl-move)**(int x, int y) |
| void | **[gl_move_end](com.radaee.view.GLLayout#function-gl-move-end)**() |
| final int | **[vGetX](com.radaee.view.GLLayout#function-vgetx)**() |
| void | **[vSetX](com.radaee.view.GLLayout#function-vsetx)**(int x) |
| final int | **[vGetY](com.radaee.view.GLLayout#function-vgety)**() |
| void | **[vSetY](com.radaee.view.GLLayout#function-vsety)**(int y) |
| final float | **[vGetZoom](com.radaee.view.GLLayout#function-vgetzoom)**() |
| final void | **[gl_zoom_set](com.radaee.view.GLLayout#function-gl-zoom-set)**(float zoom) |
| void | **[gl_zoom_set_pos](com.radaee.view.GLLayout#function-gl-zoom-set-pos)**(int vx, int vy, [PDFPos](com.radaee.view.GLLayout.PDFPos) pos) |
| void | **[gl_render](com.radaee.view.GLLayout#function-gl-render)**([GLPage](com.radaee.view.GLPage) page)<br>render page again, after page modified.  |
| void | **[gl_render](com.radaee.view.GLLayout#function-gl-render)**([GLPage](com.radaee.view.GLPage) page, float[] pdf_rect)<br>render page again for a dirty bounding box, after page modified.  |
| int | **[vFind](com.radaee.view.GLLayout#function-vfind)**(int dir) |
| void | **[vFindEnd](com.radaee.view.GLLayout#function-vfindend)**() |
| void | **[vFindDraw](com.radaee.view.GLLayout#function-vfinddraw)**(Canvas canvas) |
| final boolean | **[vHasFind](com.radaee.view.GLLayout#function-vhasfind)**() |
| final void | **[vClear](com.radaee.view.GLLayout#function-vclear)**(GL10 gl10, int color) |
| final boolean | **[vRenderFinished](com.radaee.view.GLLayout#function-vrenderfinished)**() |

**Protected Functions inherited from [com.radaee.view.GLLayout](com.radaee.view.GLLayout)**

|                | Name           |
| -------------- | -------------- |
| | **[GLLayout](com.radaee.view.GLLayout#function-gllayout)**(Context context) |
| void | **[gl_flush_range](com.radaee.view.GLLayout#function-gl-flush-range)**(GL10 gl10) |
| void | **[vFindGoto](com.radaee.view.GLLayout#function-vfindgoto)**() |

**Protected Attributes inherited from [com.radaee.view.GLLayout](com.radaee.view.GLLayout)**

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

### function GLLayoutReflow

```java
public GLLayoutReflow(
    Context context
)
```


### function vGetPage

```java
public int vGetPage(
    int vx,
    int vy
)
```


**Reimplements**: [com.radaee.view.GLLayout.vGetPage](com.radaee.view.GLLayout#function-vgetpage)


### function gl_layout

```java
public void gl_layout(
    float scale,
    boolean zoom
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_layout](com.radaee.view.GLLayout#function-gl-layout)


### function vGetPos

```java
public PDFPos vGetPos(
    int vx,
    int vy
)
```


**Reimplements**: [com.radaee.view.GLLayout.vGetPos](com.radaee.view.GLLayout#function-vgetpos)


### function vSetPos

```java
public void vSetPos(
    int vx,
    int vy,
    PDFPos pos
)
```


**Reimplements**: [com.radaee.view.GLLayout.vSetPos](com.radaee.view.GLLayout#function-vsetpos)


### function vGotoPage

```java
public void vGotoPage(
    int pageno
)
```


**Reimplements**: [com.radaee.view.GLLayout.vGotoPage](com.radaee.view.GLLayout#function-vgotopage)


### function vScrolltoPage

```java
public void vScrolltoPage(
    int pageno
)
```


**Reimplements**: [com.radaee.view.GLLayout.vScrolltoPage](com.radaee.view.GLLayout#function-vscrolltopage)


### function vSupportZoom

```java
public boolean vSupportZoom()
```


**Reimplements**: [com.radaee.view.GLLayout.vSupportZoom](com.radaee.view.GLLayout#function-vsupportzoom)


### function gl_draw

```java
public void gl_draw(
    GL10 gl10
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_draw](com.radaee.view.GLLayout#function-gl-draw)


### function gl_close

```java
public void gl_close(
    GL10 gl10
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_close](com.radaee.view.GLLayout#function-gl-close)


### function gl_click

```java
public int gl_click(
    int x,
    int y
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_click](com.radaee.view.GLLayout#function-gl-click)


### function vCanSave

```java
public boolean vCanSave()
```


**Reimplements**: [com.radaee.view.GLLayout.vCanSave](com.radaee.view.GLLayout#function-vcansave)


### function vFindStart

```java
public void vFindStart(
    String key,
    boolean match_case,
    boolean whole_word
)
```


**Reimplements**: [com.radaee.view.GLLayout.vFindStart](com.radaee.view.GLLayout#function-vfindstart)


### function gl_zoom_start

```java
public void gl_zoom_start(
    GL10 gl10
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_zoom_start](com.radaee.view.GLLayout#function-gl-zoom-start)


### function gl_zoom_confirm

```java
public void gl_zoom_confirm(
    GL10 gl10
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_zoom_confirm](com.radaee.view.GLLayout#function-gl-zoom-confirm)


### function gl_surface_create

```java
public void gl_surface_create(
    GL10 gl10
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_surface_create](com.radaee.view.GLLayout#function-gl-surface-create)


### function gl_surface_destroy

```java
public void gl_surface_destroy(
    GL10 gl10
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_surface_destroy](com.radaee.view.GLLayout#function-gl-surface-destroy)


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
---
title: com.radaee.view.GLLayoutDual

---

# com.radaee.view.GLLayoutDual





Inherits from [com.radaee.view.GLLayout](com.radaee.view.GLLayout)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GLLayoutDual](com.radaee.view.GLLayoutDual#function-gllayoutdual)**(Context context, int align, int scale_mode, boolean rtol, boolean[] horz_dual, boolean[] vert_dual) |
| void | **[gl_draw](com.radaee.view.GLLayoutDual#function-gl-draw)**(GL10 gl10) |
| int | **[vGetPage](com.radaee.view.GLLayoutDual#function-vgetpage)**(int vx, int vy) |
| void | **[gl_layout](com.radaee.view.GLLayoutDual#function-gl-layout)**(float scale, boolean zoom) |
| boolean | **[gl_fling](com.radaee.view.GLLayoutDual#function-gl-fling)**(int holdx, int holdy, float dx, float dy, float vx, float vy) |
| void | **[gl_move_end](com.radaee.view.GLLayoutDual#function-gl-move-end)**() |
| void | **[vGotoPage](com.radaee.view.GLLayoutDual#function-vgotopage)**(int pageno) |
| void | **[vScrolltoPage](com.radaee.view.GLLayoutDual#function-vscrolltopage)**(int pageno) |
| void | **[gl_zoom_set_pos](com.radaee.view.GLLayoutDual#function-gl-zoom-set-pos)**(int vx, int vy, [PDFPos](com.radaee.view.GLLayout.PDFPos) pos) |
| void | **[gl_zoom_confirm](com.radaee.view.GLLayoutDual#function-gl-zoom-confirm)**(GL10 gl10) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[gl_flush_range](com.radaee.view.GLLayoutDual#function-gl-flush-range)**(GL10 gl10) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| final int | **[SCALE_NONE](com.radaee.view.GLLayoutDual#variable-scale-none)**  |
| final int | **[SCALE_SAME_WIDTH](com.radaee.view.GLLayoutDual#variable-scale-same-width)**  |
| final int | **[SCALE_SAME_HEIGHT](com.radaee.view.GLLayoutDual#variable-scale-same-height)**  |
| final int | **[SCALE_FIT](com.radaee.view.GLLayoutDual#variable-scale-fit)**  |
| final int | **[ALIGN_CENTER](com.radaee.view.GLLayoutDual#variable-align-center)**  |
| final int | **[ALIGN_TOP](com.radaee.view.GLLayoutDual#variable-align-top)**  |
| final int | **[ALIGN_BOTTOM](com.radaee.view.GLLayoutDual#variable-align-bottom)**  |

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
| void | **[gl_surface_create](com.radaee.view.GLLayout#function-gl-surface-create)**(GL10 gl10) |
| void | **[gl_surface_destroy](com.radaee.view.GLLayout#function-gl-surface-destroy)**(GL10 gl10) |
| void | **[gl_close](com.radaee.view.GLLayout#function-gl-close)**(GL10 gl10) |
| final boolean | **[gl_is_scroll_finished](com.radaee.view.GLLayout#function-gl-is-scroll-finished)**() |
| void | **[gl_fill_color](com.radaee.view.GLLayout#function-gl-fill-color)**(GL10 gl10, int left, int top, int right, int bottom, float r, float g, float b) |
| void | **[gl_sync](com.radaee.view.GLLayout#function-gl-sync)**() |
| void | **[vSetPos](com.radaee.view.GLLayout#function-vsetpos)**(int vx, int vy, [PDFPos](com.radaee.view.GLLayout.PDFPos) pos) |
| [PDFPos](com.radaee.view.GLLayout.PDFPos) | **[vGetPos](com.radaee.view.GLLayout#function-vgetpos)**(int vx, int vy) |
| void | **[gl_reset](com.radaee.view.GLLayout#function-gl-reset)**(GL10 gl10) |
| void | **[gl_resize](com.radaee.view.GLLayout#function-gl-resize)**(int cx, int cy)<br>invoke when resize.  |
| final void | **[gl_abort_scroll](com.radaee.view.GLLayout#function-gl-abort-scroll)**() |
| void | **[gl_down](com.radaee.view.GLLayout#function-gl-down)**(int x, int y) |
| void | **[gl_move](com.radaee.view.GLLayout#function-gl-move)**(int x, int y) |
| int | **[gl_click](com.radaee.view.GLLayout#function-gl-click)**(int x, int y) |
| boolean | **[vSupportZoom](com.radaee.view.GLLayout#function-vsupportzoom)**() |
| final int | **[vGetX](com.radaee.view.GLLayout#function-vgetx)**() |
| void | **[vSetX](com.radaee.view.GLLayout#function-vsetx)**(int x) |
| final int | **[vGetY](com.radaee.view.GLLayout#function-vgety)**() |
| void | **[vSetY](com.radaee.view.GLLayout#function-vsety)**(int y) |
| final float | **[vGetZoom](com.radaee.view.GLLayout#function-vgetzoom)**() |
| final void | **[gl_zoom_set](com.radaee.view.GLLayout#function-gl-zoom-set)**(float zoom) |
| void | **[gl_zoom_start](com.radaee.view.GLLayout#function-gl-zoom-start)**(GL10 gl10) |
| void | **[gl_render](com.radaee.view.GLLayout#function-gl-render)**([GLPage](com.radaee.view.GLPage) page)<br>render page again, after page modified.  |
| void | **[gl_render](com.radaee.view.GLLayout#function-gl-render)**([GLPage](com.radaee.view.GLPage) page, float[] pdf_rect)<br>render page again for a dirty bounding box, after page modified.  |
| void | **[vFindStart](com.radaee.view.GLLayout#function-vfindstart)**(String key, boolean match_case, boolean whole_word) |
| int | **[vFind](com.radaee.view.GLLayout#function-vfind)**(int dir) |
| void | **[vFindEnd](com.radaee.view.GLLayout#function-vfindend)**() |
| boolean | **[vCanSave](com.radaee.view.GLLayout#function-vcansave)**() |
| void | **[vFindDraw](com.radaee.view.GLLayout#function-vfinddraw)**(Canvas canvas) |
| final boolean | **[vHasFind](com.radaee.view.GLLayout#function-vhasfind)**() |
| final void | **[vClear](com.radaee.view.GLLayout#function-vclear)**(GL10 gl10, int color) |
| final boolean | **[vRenderFinished](com.radaee.view.GLLayout#function-vrenderfinished)**() |

**Protected Functions inherited from [com.radaee.view.GLLayout](com.radaee.view.GLLayout)**

|                | Name           |
| -------------- | -------------- |
| | **[GLLayout](com.radaee.view.GLLayout#function-gllayout)**(Context context) |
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

### function GLLayoutDual

```java
public GLLayoutDual(
    Context context,
    int align,
    int scale_mode,
    boolean rtol,
    boolean[] horz_dual,
    boolean[] vert_dual
)
```


### function gl_draw

```java
public void gl_draw(
    GL10 gl10
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_draw](com.radaee.view.GLLayout#function-gl-draw)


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


**Reimplements**: [com.radaee.view.GLLayout.gl_fling](com.radaee.view.GLLayout#function-gl-fling)


### function gl_move_end

```java
public void gl_move_end()
```


**Reimplements**: [com.radaee.view.GLLayout.gl_move_end](com.radaee.view.GLLayout#function-gl-move-end)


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


### function gl_zoom_set_pos

```java
public void gl_zoom_set_pos(
    int vx,
    int vy,
    PDFPos pos
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_zoom_set_pos](com.radaee.view.GLLayout#function-gl-zoom-set-pos)


### function gl_zoom_confirm

```java
public void gl_zoom_confirm(
    GL10 gl10
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_zoom_confirm](com.radaee.view.GLLayout#function-gl-zoom-confirm)


## Protected Functions Documentation

### function gl_flush_range

```java
protected void gl_flush_range(
    GL10 gl10
)
```


**Reimplements**: [com.radaee.view.GLLayout.gl_flush_range](com.radaee.view.GLLayout#function-gl-flush-range)


## Public Attributes Documentation

### variable SCALE_NONE

```java
static final int SCALE_NONE = 0;
```


### variable SCALE_SAME_WIDTH

```java
static final int SCALE_SAME_WIDTH = 1;
```


### variable SCALE_SAME_HEIGHT

```java
static final int SCALE_SAME_HEIGHT = 2;
```


### variable SCALE_FIT

```java
static final int SCALE_FIT = 3;
```


### variable ALIGN_CENTER

```java
static final int ALIGN_CENTER = 0;
```


### variable ALIGN_TOP

```java
static final int ALIGN_TOP = 1;
```


### variable ALIGN_BOTTOM

```java
static final int ALIGN_BOTTOM = 2;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
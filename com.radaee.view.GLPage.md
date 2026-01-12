---
title: com.radaee.view.GLPage

---

# com.radaee.view.GLPage





Inherits from [com.radaee.view.ILayoutView.IVPage](com.radaee.view.ILayoutView.IVPage)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GLPage](com.radaee.view.GLPage#function-glpage)**([Document](com.radaee.pdf.Document) doc, int pageno) |
| final void | **[gl_render](com.radaee.view.GLPage#function-gl-render)**(GL10 gl10, [GLThread](com.radaee.view.GLThread) thread) |
| final void | **[gl_draw_curl](com.radaee.view.GLPage#function-gl-draw-curl)**(GL10 gl10, [GLThread](com.radaee.view.GLThread) thread, int def_text, int shadow_text, int type, int x, int y) |
| final void | **[gl_draw](com.radaee.view.GLPage#function-gl-draw)**(GL10 gl10, [GLThread](com.radaee.view.GLThread) thread, int def_text, int orgx, int orgy, int w, int h) |
| final void | **[gl_draw2](com.radaee.view.GLPage#function-gl-draw2)**(GL10 gl10, [GLThread](com.radaee.view.GLThread) thread, int def_text, int orgx, int orgy, int w, int h)<br>draw page with more cache.  |
| final void | **[gl_sync](com.radaee.view.GLPage#function-gl-sync)**(int orgx, int orgy, int w, int h) |
| final void | **[gl_end](com.radaee.view.GLPage#function-gl-end)**(GL10 gl10, [GLThread](com.radaee.view.GLThread) thread) |
| final void | **[gl_end_zoom](com.radaee.view.GLPage#function-gl-end-zoom)**(GL10 gl10, [GLThread](com.radaee.view.GLThread) thread) |
| final int | **[GetPageNo](com.radaee.view.GLPage#function-getpageno)**() |
| final float | **[ToPDFX](com.radaee.view.GLPage#function-topdfx)**(float x, float scrollx)<br>map x position in view to PDF coordinate  |
| final float | **[ToPDFY](com.radaee.view.GLPage#function-topdfy)**(float y, float scrolly)<br>map y position in view to PDF coordinate  |
| final float | **[ToDIBX](com.radaee.view.GLPage#function-todibx)**(float x)<br>map x to [DIB](com.radaee.pdf.DIB) coordinate  |
| final float | **[ToDIBY](com.radaee.view.GLPage#function-todiby)**(float y)<br>map y to [DIB](com.radaee.pdf.DIB) coordinate  |
| final int | **[GetVX](com.radaee.view.GLPage#function-getvx)**(float pdfx) |
| final int | **[GetVY](com.radaee.view.GLPage#function-getvy)**(float pdfy) |
| final float | **[GetScale](com.radaee.view.GLPage#function-getscale)**() |
| final float | **[ToPDFSize](com.radaee.view.GLPage#function-topdfsize)**(float val) |
| final [Matrix](com.radaee.pdf.Matrix) | **[CreateInvertMatrix](com.radaee.view.GLPage#function-createinvertmatrix)**(float scrollx, float scrolly) |
| [GLReflowCanvas](com.radaee.view.GLReflowCanvas) | **[Reflow](com.radaee.view.GLPage#function-reflow)**(int w, float scale, int gap) |
| Bitmap | **[Reflow](com.radaee.view.GLPage#function-reflow)**(int w, float scale, boolean render_images) |
| boolean | **[vFinished](com.radaee.view.GLPage#function-vfinished)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| final void | **[gl_layout](com.radaee.view.GLPage#function-gl-layout)**(int x, int y, float scale) |
| final void | **[gl_layout](com.radaee.view.GLPage#function-gl-layout)**(int w, int h) |
| final void | **[gl_alloc](com.radaee.view.GLPage#function-gl-alloc)**() |
| void | **[gl_set_dirty](com.radaee.view.GLPage#function-gl-set-dirty)**()<br>set whole page as dirty  |
| void | **[gl_set_dirty](com.radaee.view.GLPage#function-gl-set-dirty)**(float pdfl, float pdft, float pdfr, float pdfb)<br>set dirty for a area  |
| final void | **[gl_zoom_start](com.radaee.view.GLPage#function-gl-zoom-start)**(GL10 gl10, [GLThread](com.radaee.view.GLThread) thread) |
| final int | **[GetLeft](com.radaee.view.GLPage#function-getleft)**() |
| final int | **[GetTop](com.radaee.view.GLPage#function-gettop)**() |
| final int | **[GetRight](com.radaee.view.GLPage#function-getright)**() |
| final int | **[GetBottom](com.radaee.view.GLPage#function-getbottom)**() |
| final int | **[GetWidth](com.radaee.view.GLPage#function-getwidth)**() |
| final int | **[GetHeight](com.radaee.view.GLPage#function-getheight)**() |
| final float | **[GetPDFX](com.radaee.view.GLPage#function-getpdfx)**(int vx) |
| final float | **[GetPDFY](com.radaee.view.GLPage#function-getpdfy)**(int vy) |

## Public Functions Documentation

### function GLPage

```java
public GLPage(
    Document doc,
    int pageno
)
```


### function gl_render

```java
public final void gl_render(
    GL10 gl10,
    GLThread thread
)
```


### function gl_draw_curl

```java
public final void gl_draw_curl(
    GL10 gl10,
    GLThread thread,
    int def_text,
    int shadow_text,
    int type,
    int x,
    int y
)
```


### function gl_draw

```java
public final void gl_draw(
    GL10 gl10,
    GLThread thread,
    int def_text,
    int orgx,
    int orgy,
    int w,
    int h
)
```


### function gl_draw2

```java
public final void gl_draw2(
    GL10 gl10,
    GLThread thread,
    int def_text,
    int orgx,
    int orgy,
    int w,
    int h
)
```

draw page with more cache. 

**Parameters**: 

  * **gl10** 
  * **thread** 
  * **def_text** 
  * **orgx** 
  * **orgy** 
  * **w** 
  * **h** 


### function gl_sync

```java
public final void gl_sync(
    int orgx,
    int orgy,
    int w,
    int h
)
```


### function gl_end

```java
public final void gl_end(
    GL10 gl10,
    GLThread thread
)
```


### function gl_end_zoom

```java
public final void gl_end_zoom(
    GL10 gl10,
    GLThread thread
)
```


### function GetPageNo

```java
public final int GetPageNo()
```


**Reimplements**: [com.radaee.view.ILayoutView.IVPage.GetPageNo](com.radaee.view.ILayoutView.IVPage#function-getpageno)


### function ToPDFX

```java
public final float ToPDFX(
    float x,
    float scrollx
)
```

map x position in view to PDF coordinate 

**Parameters**: 

  * **x** x position in view 
  * **scrollx** x scroll position 


**Return**: 

**Reimplements**: [com.radaee.view.ILayoutView.IVPage.ToPDFX](com.radaee.view.ILayoutView.IVPage#function-topdfx)


### function ToPDFY

```java
public final float ToPDFY(
    float y,
    float scrolly
)
```

map y position in view to PDF coordinate 

**Parameters**: 

  * **y** y position in view 
  * **scrolly** y scroll position 


**Return**: 

**Reimplements**: [com.radaee.view.ILayoutView.IVPage.ToPDFY](com.radaee.view.ILayoutView.IVPage#function-topdfy)


### function ToDIBX

```java
public final float ToDIBX(
    float x
)
```

map x to [DIB](com.radaee.pdf.DIB) coordinate 

**Parameters**: 

  * **x** x position in PDF coordinate 


**Return**: 

**Reimplements**: [com.radaee.view.ILayoutView.IVPage.ToDIBX](com.radaee.view.ILayoutView.IVPage#function-todibx)


### function ToDIBY

```java
public final float ToDIBY(
    float y
)
```

map y to [DIB](com.radaee.pdf.DIB) coordinate 

**Parameters**: 

  * **y** y position in PDF coordinate 


**Return**: 

**Reimplements**: [com.radaee.view.ILayoutView.IVPage.ToDIBY](com.radaee.view.ILayoutView.IVPage#function-todiby)


### function GetVX

```java
public final int GetVX(
    float pdfx
)
```


**Reimplements**: [com.radaee.view.ILayoutView.IVPage.GetVX](com.radaee.view.ILayoutView.IVPage#function-getvx)


### function GetVY

```java
public final int GetVY(
    float pdfy
)
```


**Reimplements**: [com.radaee.view.ILayoutView.IVPage.GetVY](com.radaee.view.ILayoutView.IVPage#function-getvy)


### function GetScale

```java
public final float GetScale()
```


### function ToPDFSize

```java
public final float ToPDFSize(
    float val
)
```


**Reimplements**: [com.radaee.view.ILayoutView.IVPage.ToPDFSize](com.radaee.view.ILayoutView.IVPage#function-topdfsize)


### function CreateInvertMatrix

```java
public final Matrix CreateInvertMatrix(
    float scrollx,
    float scrolly
)
```


**Reimplements**: [com.radaee.view.ILayoutView.IVPage.CreateInvertMatrix](com.radaee.view.ILayoutView.IVPage#function-createinvertmatrix)


### function Reflow

```java
public GLReflowCanvas Reflow(
    int w,
    float scale,
    int gap
)
```


### function Reflow

```java
public Bitmap Reflow(
    int w,
    float scale,
    boolean render_images
)
```


### function vFinished

```java
public boolean vFinished()
```


## Protected Functions Documentation

### function gl_layout

```java
protected final void gl_layout(
    int x,
    int y,
    float scale
)
```


### function gl_layout

```java
protected final void gl_layout(
    int w,
    int h
)
```


### function gl_alloc

```java
protected final void gl_alloc()
```


### function gl_set_dirty

```java
protected void gl_set_dirty()
```

set whole page as dirty 

### function gl_set_dirty

```java
protected void gl_set_dirty(
    float pdfl,
    float pdft,
    float pdfr,
    float pdfb
)
```

set dirty for a area 

**Parameters**: 

  * **pdfl** left of dirty bounding box 
  * **pdft** top of dirty bounding box 
  * **pdfr** right of dirty bounding box 
  * **pdfb** bottom of dirty bounding box 


### function gl_zoom_start

```java
protected final void gl_zoom_start(
    GL10 gl10,
    GLThread thread
)
```


### function GetLeft

```java
protected final int GetLeft()
```


### function GetTop

```java
protected final int GetTop()
```


### function GetRight

```java
protected final int GetRight()
```


### function GetBottom

```java
protected final int GetBottom()
```


### function GetWidth

```java
protected final int GetWidth()
```


### function GetHeight

```java
protected final int GetHeight()
```


### function GetPDFX

```java
protected final float GetPDFX(
    int vx
)
```


### function GetPDFY

```java
protected final float GetPDFY(
    int vy
)
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
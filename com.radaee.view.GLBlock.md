---
title: com.radaee.view.GLBlock

---

# com.radaee.view.GLBlock





## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[drawQuadColor](com.radaee.view.GLBlock#function-drawquadcolor)**(GL10 gl10, int text_white, int vx00, int vy00, int vx10, int vy10, int vx01, int vy01, int vx11, int vy11, float r, float g, float b) |
| void | **[drawQuadFixed](com.radaee.view.GLBlock#function-drawquadfixed)**(GL10 gl10, int vx00, int vy00, int vx10, int vy10, int vx01, int vy01, int vx11, int vy11, int tx00, int ty00, int tx10, int ty10, int tx01, int ty01, int tx11, int ty11) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| IntBuffer | **[create_buf](com.radaee.view.GLBlock#function-create-buf)**(int[] val) |
| ByteBuffer | **[create_buf](com.radaee.view.GLBlock#function-create-buf)**(byte[] val) |
| | **[GLBlock](com.radaee.view.GLBlock#function-glblock)**(GLBlock src, [Document](com.radaee.pdf.Document) doc) |
| | **[GLBlock](com.radaee.view.GLBlock#function-glblock)**([Document](com.radaee.pdf.Document) doc, int pageno, float scale, int x, int y, int w, int h, int ph) |
| final boolean | **[has_render](com.radaee.view.GLBlock#function-has-render)**() |
| final boolean | **[is_rendering](com.radaee.view.GLBlock#function-is-rendering)**() |
| final void | **[bk_render](com.radaee.view.GLBlock#function-bk-render)**() |
| final void | **[bk_destroy](com.radaee.view.GLBlock#function-bk-destroy)**() |
| final boolean | **[gl_start](com.radaee.view.GLBlock#function-gl-start)**() |
| final boolean | **[gl_end](com.radaee.view.GLBlock#function-gl-end)**(GL10 gl10) |
| final void | **[gl_draw](com.radaee.view.GLBlock#function-gl-draw)**(GL10 gl10, int def_text, int left, int top, int right, int bottom) |
| final void | **[gl_draw_curl](com.radaee.view.GLBlock#function-gl-draw-curl)**(GL10 gl10, int def_text, int type, int x, int y, int text_shadow) |
| final boolean | **[gl_make_text](com.radaee.view.GLBlock#function-gl-make-text)**() |
| final boolean | **[isCross](com.radaee.view.GLBlock#function-iscross)**(int left, int top, int right, int bottom) |
| final int | **[GetX](com.radaee.view.GLBlock#function-getx)**() |
| final int | **[GetY](com.radaee.view.GLBlock#function-gety)**() |
| final int | **[GetRight](com.radaee.view.GLBlock#function-getright)**() |
| final int | **[GetBottom](com.radaee.view.GLBlock#function-getbottom)**() |
| final int | **[GetW](com.radaee.view.GLBlock#function-getw)**() |
| final int | **[GetH](com.radaee.view.GLBlock#function-geth)**() |
| final int | **[GetPageNo](com.radaee.view.GLBlock#function-getpageno)**() |
| void | **[finalize](com.radaee.view.GLBlock#function-finalize)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[m_cell_size](com.radaee.view.GLBlock#variable-m-cell-size)**  |

## Public Functions Documentation

### function drawQuadColor

```java
public static void drawQuadColor(
    GL10 gl10,
    int text_white,
    int vx00,
    int vy00,
    int vx10,
    int vy10,
    int vx01,
    int vy01,
    int vx11,
    int vy11,
    float r,
    float g,
    float b
)
```


### function drawQuadFixed

```java
public static void drawQuadFixed(
    GL10 gl10,
    int vx00,
    int vy00,
    int vx10,
    int vy10,
    int vx01,
    int vy01,
    int vx11,
    int vy11,
    int tx00,
    int ty00,
    int tx10,
    int ty10,
    int tx01,
    int ty01,
    int tx11,
    int ty11
)
```


## Protected Functions Documentation

### function create_buf

```java
protected static IntBuffer create_buf(
    int[] val
)
```


### function create_buf

```java
protected static ByteBuffer create_buf(
    byte[] val
)
```


### function GLBlock

```java
protected GLBlock(
    GLBlock src,
    Document doc
)
```


### function GLBlock

```java
protected GLBlock(
    Document doc,
    int pageno,
    float scale,
    int x,
    int y,
    int w,
    int h,
    int ph
)
```


### function has_render

```java
protected final boolean has_render()
```


### function is_rendering

```java
protected final boolean is_rendering()
```


### function bk_render

```java
protected final void bk_render()
```


### function bk_destroy

```java
protected final void bk_destroy()
```


### function gl_start

```java
protected final boolean gl_start()
```


### function gl_end

```java
protected final boolean gl_end(
    GL10 gl10
)
```


### function gl_draw

```java
protected final void gl_draw(
    GL10 gl10,
    int def_text,
    int left,
    int top,
    int right,
    int bottom
)
```


### function gl_draw_curl

```java
protected final void gl_draw_curl(
    GL10 gl10,
    int def_text,
    int type,
    int x,
    int y,
    int text_shadow
)
```


### function gl_make_text

```java
protected final boolean gl_make_text()
```


### function isCross

```java
protected final boolean isCross(
    int left,
    int top,
    int right,
    int bottom
)
```


### function GetX

```java
protected final int GetX()
```


### function GetY

```java
protected final int GetY()
```


### function GetRight

```java
protected final int GetRight()
```


### function GetBottom

```java
protected final int GetBottom()
```


### function GetW

```java
protected final int GetW()
```


### function GetH

```java
protected final int GetH()
```


### function GetPageNo

```java
protected final int GetPageNo()
```


### function finalize

```java
protected void finalize()
```


## Public Attributes Documentation

### variable m_cell_size

```java
static int m_cell_size = 0;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
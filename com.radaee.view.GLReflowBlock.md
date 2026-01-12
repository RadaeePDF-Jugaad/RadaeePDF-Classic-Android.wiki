---
title: com.radaee.view.GLReflowBlock

---

# com.radaee.view.GLReflowBlock





## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GLReflowBlock](com.radaee.view.GLReflowBlock#function-glreflowblock)**([Page](com.radaee.pdf.Page) page, int pageno, int y, int w, int h, int gap) |
| int | **[GetPageNo](com.radaee.view.GLReflowBlock#function-getpageno)**() |
| boolean | **[render_cancel](com.radaee.view.GLReflowBlock#function-render-cancel)**() |
| boolean | **[render_start](com.radaee.view.GLReflowBlock#function-render-start)**() |
| boolean | **[render](com.radaee.view.GLReflowBlock#function-render)**() |
| void | **[destroy](com.radaee.view.GLReflowBlock#function-destroy)**() |
| boolean | **[gl_in_range](com.radaee.view.GLReflowBlock#function-gl-in-range)**(int y, int h) |
| void | **[gl_draw](com.radaee.view.GLReflowBlock#function-gl-draw)**(GL10 gl10, int def_text, int vy, int vh) |
| void | **[gl_close](com.radaee.view.GLReflowBlock#function-gl-close)**(GL10 gl10) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| IntBuffer | **[create_buf](com.radaee.view.GLReflowBlock#function-create-buf)**(int[] val) |
| ByteBuffer | **[create_buf](com.radaee.view.GLReflowBlock#function-create-buf)**(byte[] val) |

## Public Functions Documentation

### function GLReflowBlock

```java
public GLReflowBlock(
    Page page,
    int pageno,
    int y,
    int w,
    int h,
    int gap
)
```


### function GetPageNo

```java
public int GetPageNo()
```


### function render_cancel

```java
public boolean render_cancel()
```


### function render_start

```java
public boolean render_start()
```


### function render

```java
public boolean render()
```


### function destroy

```java
public void destroy()
```


### function gl_in_range

```java
public boolean gl_in_range(
    int y,
    int h
)
```


### function gl_draw

```java
public void gl_draw(
    GL10 gl10,
    int def_text,
    int vy,
    int vh
)
```


### function gl_close

```java
public void gl_close(
    GL10 gl10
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


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
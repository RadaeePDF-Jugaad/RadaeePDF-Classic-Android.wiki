---
title: com.radaee.pdf.VNPage.VNPageListener

---

# com.radaee.pdf.VNPage.VNPageListener





Inherited by [com.radaee.view.VThread](com.radaee.view.VThread)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[Render](com.radaee.pdf.VNPage.VNPageListener#function-render)**(long vcache) |
| void | **[Dealloc](com.radaee.pdf.VNPage.VNPageListener#function-dealloc)**(long vcache) |
| void | **[BlkRender](com.radaee.pdf.VNPage.VNPageListener#function-blkrender)**(long block) |
| void | **[BlkDealloc](com.radaee.pdf.VNPage.VNPageListener#function-blkdealloc)**(long block) |
| boolean | **[Draw](com.radaee.pdf.VNPage.VNPageListener#function-draw)**(long block, Canvas canvas, int src_left, int src_top, int src_right, int src_bottom, int dst_left, int dst_top, int dst_right, int dst_bottom) |

## Public Functions Documentation

### function Render

```java
public void Render(
    long vcache
)
```


**Reimplemented by**: [com.radaee.view.VThread.Render](com.radaee.view.VThread#function-render)


### function Dealloc

```java
public void Dealloc(
    long vcache
)
```


**Reimplemented by**: [com.radaee.view.VThread.Dealloc](com.radaee.view.VThread#function-dealloc)


### function BlkRender

```java
public void BlkRender(
    long block
)
```


**Reimplemented by**: [com.radaee.view.VThread.BlkRender](com.radaee.view.VThread#function-blkrender)


### function BlkDealloc

```java
public void BlkDealloc(
    long block
)
```


**Reimplemented by**: [com.radaee.view.VThread.BlkDealloc](com.radaee.view.VThread#function-blkdealloc)


### function Draw

```java
public boolean Draw(
    long block,
    Canvas canvas,
    int src_left,
    int src_top,
    int src_right,
    int src_bottom,
    int dst_left,
    int dst_top,
    int dst_right,
    int dst_bottom
)
```


**Reimplemented by**: [com.radaee.view.VThread.Draw](com.radaee.view.VThread#function-draw)


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
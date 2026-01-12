---
title: com.radaee.view.VThread

---

# com.radaee.view.VThread





Inherits from HandlerThread, [com.radaee.pdf.VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[start](com.radaee.view.VThread#function-start)**() |
| synchronized void | **[destroy](com.radaee.view.VThread#function-destroy)**() |
| void | **[Render](com.radaee.view.VThread#function-render)**(long vcache) |
| void | **[Dealloc](com.radaee.view.VThread#function-dealloc)**(long vcache) |
| void | **[BlkRender](com.radaee.view.VThread#function-blkrender)**(long block) |
| void | **[BlkDealloc](com.radaee.view.VThread#function-blkdealloc)**(long block) |
| boolean | **[Draw](com.radaee.view.VThread#function-draw)**(long block, Canvas canvas, int src_left, int src_top, int src_right, int src_bottom, int dst_left, int dst_top, int dst_right, int dst_bottom) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[VThread](com.radaee.view.VThread#function-vthread)**(Handler hand_ui) |
| void | **[onLooperPrepared](com.radaee.view.VThread#function-onlooperprepared)**() |
| void | **[start_find](com.radaee.view.VThread#function-start-find)**([VFinder](com.radaee.view.VFinder) finder) |
| synchronized void | **[wait_pending](com.radaee.view.VThread#function-wait-pending)**() |

## Public Functions Documentation

### function start

```java
public void start()
```


### function destroy

```java
public synchronized void destroy()
```


### function Render

```java
public void Render(
    long vcache
)
```


**Reimplements**: [com.radaee.pdf.VNPage.VNPageListener.Render](com.radaee.pdf.VNPage.VNPageListener#function-render)


### function Dealloc

```java
public void Dealloc(
    long vcache
)
```


**Reimplements**: [com.radaee.pdf.VNPage.VNPageListener.Dealloc](com.radaee.pdf.VNPage.VNPageListener#function-dealloc)


### function BlkRender

```java
public void BlkRender(
    long block
)
```


**Reimplements**: [com.radaee.pdf.VNPage.VNPageListener.BlkRender](com.radaee.pdf.VNPage.VNPageListener#function-blkrender)


### function BlkDealloc

```java
public void BlkDealloc(
    long block
)
```


**Reimplements**: [com.radaee.pdf.VNPage.VNPageListener.BlkDealloc](com.radaee.pdf.VNPage.VNPageListener#function-blkdealloc)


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


**Reimplements**: [com.radaee.pdf.VNPage.VNPageListener.Draw](com.radaee.pdf.VNPage.VNPageListener#function-draw)


## Protected Functions Documentation

### function VThread

```java
protected VThread(
    Handler hand_ui
)
```


### function onLooperPrepared

```java
protected void onLooperPrepared()
```


### function start_find

```java
protected void start_find(
    VFinder finder
)
```


### function wait_pending

```java
protected synchronized void wait_pending()
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
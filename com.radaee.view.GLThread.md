---
title: com.radaee.view.GLThread

---

# com.radaee.view.GLThread





Inherits from Thread

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[run](com.radaee.view.GLThread#function-run)**() |
| void | **[render_start](com.radaee.view.GLThread#function-render-start)**([GLBlock](com.radaee.view.GLBlock) blk) |
| boolean | **[render_end](com.radaee.view.GLThread#function-render-end)**(GL10 gl10, [GLBlock](com.radaee.view.GLBlock) blk) |
| void | **[start](com.radaee.view.GLThread#function-start)**() |
| void | **[set_handler](com.radaee.view.GLThread#function-set-handler)**(Handler hand_gl) |
| synchronized void | **[destroy](com.radaee.view.GLThread#function-destroy)**() |
| void | **[reflow_start](com.radaee.view.GLThread#function-reflow-start)**([GLReflowBlock](com.radaee.view.GLReflowBlock) blk) |
| void | **[reflow_end](com.radaee.view.GLThread#function-reflow-end)**([GLReflowBlock](com.radaee.view.GLReflowBlock) blk) |
| void | **[reflow_destroy_page](com.radaee.view.GLThread#function-reflow-destroy-page)**([Page](com.radaee.pdf.Page) page) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[find_start](com.radaee.view.GLThread#function-find-start)**([VFinder](com.radaee.view.VFinder) finder) |

## Public Functions Documentation

### function run

```java
public void run()
```


### function render_start

```java
public void render_start(
    GLBlock blk
)
```


### function render_end

```java
public boolean render_end(
    GL10 gl10,
    GLBlock blk
)
```


### function start

```java
public void start()
```


### function set_handler

```java
public void set_handler(
    Handler hand_gl
)
```


### function destroy

```java
public synchronized void destroy()
```


### function reflow_start

```java
public void reflow_start(
    GLReflowBlock blk
)
```


### function reflow_end

```java
public void reflow_end(
    GLReflowBlock blk
)
```


### function reflow_destroy_page

```java
public void reflow_destroy_page(
    Page page
)
```


## Protected Functions Documentation

### function find_start

```java
protected void find_start(
    VFinder finder
)
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
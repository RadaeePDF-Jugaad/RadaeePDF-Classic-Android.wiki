---
title: com.radaee.view.PDFVThread
summary: Inner class. 

---

# com.radaee.view.PDFVThread



Inner class.  [More...](#detailed-description)

Inherits from Thread

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[start](com.radaee.view.PDFVThread#function-start)**() |
| void | **[run](com.radaee.view.PDFVThread#function-run)**() |
| final void | **[start_render](com.radaee.view.PDFVThread#function-start-render)**([PDFVPage](com.radaee.view.PDFVPage) page) |
| synchronized void | **[destroy](com.radaee.view.PDFVThread#function-destroy)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFVThread](com.radaee.view.PDFVThread#function-pdfvthread)**(Handler hand_ui) |
| final void | **[start_render_thumb](com.radaee.view.PDFVThread#function-start-render-thumb)**([PDFVPage](com.radaee.view.PDFVPage) page) |
| final void | **[end_render](com.radaee.view.PDFVThread#function-end-render)**([PDFVPage](com.radaee.view.PDFVPage) page) |
| final void | **[start_find](com.radaee.view.PDFVThread#function-start-find)**([PDFVFinder](com.radaee.view.PDFVFinder) finder) |

## Detailed Description

```java
public class com.radaee.view.PDFVThread;
```

Inner class. 



 developer should not use this. 

## Public Functions Documentation

### function start

```java
public void start()
```


### function run

```java
public void run()
```


### function start_render

```java
public final void start_render(
    PDFVPage page
)
```


### function destroy

```java
public synchronized void destroy()
```


## Protected Functions Documentation

### function PDFVThread

```java
protected PDFVThread(
    Handler hand_ui
)
```


### function start_render_thumb

```java
protected final void start_render_thumb(
    PDFVPage page
)
```


### function end_render

```java
protected final void end_render(
    PDFVPage page
)
```


### function start_find

```java
protected final void start_find(
    PDFVFinder finder
)
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
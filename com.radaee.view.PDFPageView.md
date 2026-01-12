---
title: com.radaee.view.PDFPageView
summary: Created by radaee on 2015/3/13. 

---

# com.radaee.view.PDFPageView



Created by radaee on 2015/3/13. 

Inherits from View

## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[PageListener](com.radaee.view.PDFPageView.PageListener)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFPageView](com.radaee.view.PDFPageView#function-pdfpageview)**(Context context) |
| | **[PDFPageView](com.radaee.view.PDFPageView#function-pdfpageview)**(Context context, AttributeSet attrs) |
| void | **[vOpen](com.radaee.view.PDFPageView#function-vopen)**([VThread](com.radaee.view.VThread) thread, [VThread](com.radaee.view.VThread) thread_cache, [Document](com.radaee.pdf.Document) doc, int pageno, int fit_type)<br>open page as single View.  |
| boolean | **[vIsOpened](com.radaee.view.PDFPageView#function-visopened)**() |
| void | **[vFreeCache](com.radaee.view.PDFPageView#function-vfreecache)**() |
| void | **[vClose](com.radaee.view.PDFPageView#function-vclose)**() |
| final int | **[PDFGetPageNO](com.radaee.view.PDFPageView#function-pdfgetpageno)**() |
| void | **[computeScroll](com.radaee.view.PDFPageView#function-computescroll)**() |
| boolean | **[onTouchEvent](com.radaee.view.PDFPageView#function-ontouchevent)**(MotionEvent event) |
| boolean | **[vIsRenderFinish](com.radaee.view.PDFPageView#function-visrenderfinish)**() |
| void | **[vRenderFinish](com.radaee.view.PDFPageView#function-vrenderfinish)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[onSizeChanged](com.radaee.view.PDFPageView#function-onsizechanged)**(int w, int h, int oldw, int oldh) |
| void | **[onDraw](com.radaee.view.PDFPageView#function-ondraw)**(Canvas canvas) |
| void | **[finalize](com.radaee.view.PDFPageView#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| final int | **[STA_NONE](com.radaee.view.PDFPageView#variable-sta-none)**  |
| final int | **[STA_ZOOM](com.radaee.view.PDFPageView#variable-sta-zoom)**  |

## Public Functions Documentation

### function PDFPageView

```java
public PDFPageView(
    Context context
)
```


### function PDFPageView

```java
public PDFPageView(
    Context context,
    AttributeSet attrs
)
```


### function vOpen

```java
public void vOpen(
    VThread thread,
    VThread thread_cache,
    Document doc,
    int pageno,
    int fit_type
)
```

open page as single View. 

**Parameters**: 

  * **thread** 
  * **thread_cache** 
  * **doc** 
  * **pageno** 
  * **fit_type** 0: fit screen. 1: fit width. 2: fit height. 


### function vIsOpened

```java
public boolean vIsOpened()
```


### function vFreeCache

```java
public void vFreeCache()
```


### function vClose

```java
public void vClose()
```


### function PDFGetPageNO

```java
public final int PDFGetPageNO()
```


### function computeScroll

```java
public void computeScroll()
```


### function onTouchEvent

```java
public boolean onTouchEvent(
    MotionEvent event
)
```


### function vIsRenderFinish

```java
public boolean vIsRenderFinish()
```


### function vRenderFinish

```java
public void vRenderFinish()
```


## Protected Functions Documentation

### function onSizeChanged

```java
protected void onSizeChanged(
    int w,
    int h,
    int oldw,
    int oldh
)
```


### function onDraw

```java
protected void onDraw(
    Canvas canvas
)
```


### function finalize

```java
protected void finalize()
```


## Protected Attributes Documentation

### variable STA_NONE

```java
static final int STA_NONE = 0;
```


### variable STA_ZOOM

```java
static final int STA_ZOOM = 1;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
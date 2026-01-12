---
title: com.radaee.view.PDFViewPager
summary: Created by radaee on 2015/5/14. 

---

# com.radaee.view.PDFViewPager



Created by radaee on 2015/5/14. 

Inherits from ViewPager

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFViewPager](com.radaee.view.PDFViewPager#function-pdfviewpager)**(Context context) |
| | **[PDFViewPager](com.radaee.view.PDFViewPager#function-pdfviewpager)**(Context context, AttributeSet attrs) |
| void | **[PDFOpen](com.radaee.view.PDFViewPager#function-pdfopen)**([Document](com.radaee.pdf.Document) doc, int fit_type) |
| void | **[PDFClose](com.radaee.view.PDFViewPager#function-pdfclose)**() |
| boolean | **[onTouchEvent](com.radaee.view.PDFViewPager#function-ontouchevent)**(MotionEvent ev) |
| boolean | **[onInterceptTouchEvent](com.radaee.view.PDFViewPager#function-onintercepttouchevent)**(MotionEvent ev) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.view.PDFViewPager#function-finalize)**() |

## Public Functions Documentation

### function PDFViewPager

```java
public PDFViewPager(
    Context context
)
```


### function PDFViewPager

```java
public PDFViewPager(
    Context context,
    AttributeSet attrs
)
```


### function PDFOpen

```java
public void PDFOpen(
    Document doc,
    int fit_type
)
```


**Parameters**: 

  * **doc** 
  * **fit_type** page fit mode: 0- fit screen. 1- fit width. 2- fit height. 


### function PDFClose

```java
public void PDFClose()
```


### function onTouchEvent

```java
public boolean onTouchEvent(
    MotionEvent ev
)
```


### function onInterceptTouchEvent

```java
public boolean onInterceptTouchEvent(
    MotionEvent ev
)
```


## Protected Functions Documentation

### function finalize

```java
protected void finalize()
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
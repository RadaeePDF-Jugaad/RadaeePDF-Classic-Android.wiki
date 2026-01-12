---
title: com.radaee.view.PDFVCache

---

# com.radaee.view.PDFVCache





## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[Render](com.radaee.view.PDFVCache#function-render)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFVCache](com.radaee.view.PDFVCache#function-pdfvcache)**([Document](com.radaee.pdf.Document) doc, int pageno, float scale, int w, int h) |
| final boolean | **[UIIsSame](com.radaee.view.PDFVCache#function-uiissame)**(float scale, int w, int h) |
| void | **[Clear](com.radaee.view.PDFVCache#function-clear)**() |
| final void | **[UIRenderCancel](com.radaee.view.PDFVCache#function-uirendercancel)**() |
| void | **[RenderThumb](com.radaee.view.PDFVCache#function-renderthumb)**() |
| void | **[finalize](com.radaee.view.PDFVCache#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [Document](com.radaee.pdf.Document) | **[m_doc](com.radaee.view.PDFVCache#variable-m-doc)**  |
| int | **[m_pageno](com.radaee.view.PDFVCache#variable-m-pageno)**  |
| [Page](com.radaee.pdf.Page) | **[m_page](com.radaee.view.PDFVCache#variable-m-page)**  |
| float | **[m_scale](com.radaee.view.PDFVCache#variable-m-scale)**  |
| [DIB](com.radaee.pdf.DIB) | **[m_dib](com.radaee.view.PDFVCache#variable-m-dib)**  |
| int | **[m_dibw](com.radaee.view.PDFVCache#variable-m-dibw)**  |
| int | **[m_dibh](com.radaee.view.PDFVCache#variable-m-dibh)**  |
| int | **[m_status](com.radaee.view.PDFVCache#variable-m-status)**  |

## Public Functions Documentation

### function Render

```java
public void Render()
```


## Protected Functions Documentation

### function PDFVCache

```java
protected PDFVCache(
    Document doc,
    int pageno,
    float scale,
    int w,
    int h
)
```


### function UIIsSame

```java
protected final boolean UIIsSame(
    float scale,
    int w,
    int h
)
```


### function Clear

```java
protected void Clear()
```


### function UIRenderCancel

```java
protected final void UIRenderCancel()
```


### function RenderThumb

```java
protected void RenderThumb()
```


### function finalize

```java
protected void finalize()
```


## Protected Attributes Documentation

### variable m_doc

```java
Document m_doc;
```


### variable m_pageno

```java
int m_pageno;
```


### variable m_page

```java
Page m_page = null;
```


### variable m_scale

```java
float m_scale = 1;
```


### variable m_dib

```java
DIB m_dib = null;
```


### variable m_dibw

```java
int m_dibw = 0;
```


### variable m_dibh

```java
int m_dibh = 0;
```


### variable m_status

```java
int m_status = 0;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
---
title: com.radaee.view.PDFVSel

---

# com.radaee.view.PDFVSel





## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFVSel](com.radaee.view.PDFVSel#function-pdfvsel)**([Page](com.radaee.pdf.Page) page) |
| void | **[Clear](com.radaee.view.PDFVSel#function-clear)**() |
| int[] | **[GetRect1](com.radaee.view.PDFVSel#function-getrect1)**(float scale, float page_height, int orgx, int orgy) |
| int[] | **[GetRect2](com.radaee.view.PDFVSel#function-getrect2)**(float scale, float page_height, int orgx, int orgy) |
| void | **[SetSel](com.radaee.view.PDFVSel#function-setsel)**(float x1, float y1, float x2, float y2) |
| boolean | **[SetSelMarkup](com.radaee.view.PDFVSel#function-setselmarkup)**(int type) |
| String | **[GetSelString](com.radaee.view.PDFVSel#function-getselstring)**() |
| void | **[DrawSel](com.radaee.view.PDFVSel#function-drawsel)**(Canvas canvas, float scale, float page_height, int orgx, int orgy) |
| void | **[DrawSel](com.radaee.view.PDFVSel#function-drawsel)**([BMP](com.radaee.pdf.BMP) bmp, float scale, float page_height, int orgx, int orgy) |
| void | **[DrawSelToDIB](com.radaee.view.PDFVSel#function-drawseltodib)**([DIB](com.radaee.pdf.DIB) dib, float scale, float page_height, int orgx, int orgy) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [Page](com.radaee.pdf.Page) | **[m_page](com.radaee.view.PDFVSel#variable-m-page)**  |
| int | **[m_index1](com.radaee.view.PDFVSel#variable-m-index1)**  |
| int | **[m_index2](com.radaee.view.PDFVSel#variable-m-index2)**  |
| boolean | **[m_ok](com.radaee.view.PDFVSel#variable-m-ok)**  |
| boolean | **[m_swiped](com.radaee.view.PDFVSel#variable-m-swiped)**  |

## Protected Functions Documentation

### function PDFVSel

```java
protected PDFVSel(
    Page page
)
```


### function Clear

```java
protected void Clear()
```


### function GetRect1

```java
protected int[] GetRect1(
    float scale,
    float page_height,
    int orgx,
    int orgy
)
```


### function GetRect2

```java
protected int[] GetRect2(
    float scale,
    float page_height,
    int orgx,
    int orgy
)
```


### function SetSel

```java
protected void SetSel(
    float x1,
    float y1,
    float x2,
    float y2
)
```


### function SetSelMarkup

```java
protected boolean SetSelMarkup(
    int type
)
```


### function GetSelString

```java
protected String GetSelString()
```


### function DrawSel

```java
protected void DrawSel(
    Canvas canvas,
    float scale,
    float page_height,
    int orgx,
    int orgy
)
```


### function DrawSel

```java
protected void DrawSel(
    BMP bmp,
    float scale,
    float page_height,
    int orgx,
    int orgy
)
```


### function DrawSelToDIB

```java
protected void DrawSelToDIB(
    DIB dib,
    float scale,
    float page_height,
    int orgx,
    int orgy
)
```


## Protected Attributes Documentation

### variable m_page

```java
Page m_page;
```


### variable m_index1

```java
int m_index1;
```


### variable m_index2

```java
int m_index2;
```


### variable m_ok

```java
boolean m_ok = false;
```


### variable m_swiped

```java
boolean m_swiped = false;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
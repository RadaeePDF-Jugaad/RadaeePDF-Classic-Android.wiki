---
title: com.radaee.view.VSel

---

# com.radaee.view.VSel





## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[VSel](com.radaee.view.VSel#function-vsel)**([Page](com.radaee.pdf.Page) page) |
| void | **[Clear](com.radaee.view.VSel#function-clear)**() |
| int[] | **[GetRect1](com.radaee.view.VSel#function-getrect1)**(float scale, float page_height, int orgx, int orgy) |
| int[] | **[GetRect2](com.radaee.view.VSel#function-getrect2)**(float scale, float page_height, int orgx, int orgy) |
| void | **[SetSel](com.radaee.view.VSel#function-setsel)**(float x1, float y1, float x2, float y2) |
| [Page](com.radaee.pdf.Page) | **[GetPage](com.radaee.view.VSel#function-getpage)**() |
| boolean | **[SetSelMarkup](com.radaee.view.VSel#function-setselmarkup)**(int type) |
| String | **[GetSelString](com.radaee.view.VSel#function-getselstring)**() |
| void | **[DrawSel](com.radaee.view.VSel#function-drawsel)**(Canvas canvas, float scale, float page_height, int orgx, int orgy) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [Page](com.radaee.pdf.Page) | **[m_page](com.radaee.view.VSel#variable-m-page)**  |
| int | **[m_index1](com.radaee.view.VSel#variable-m-index1)**  |
| int | **[m_index2](com.radaee.view.VSel#variable-m-index2)**  |
| boolean | **[m_ok](com.radaee.view.VSel#variable-m-ok)**  |
| boolean | **[m_swiped](com.radaee.view.VSel#variable-m-swiped)**  |

## Public Functions Documentation

### function VSel

```java
public VSel(
    Page page
)
```


### function Clear

```java
public void Clear()
```


### function GetRect1

```java
public int[] GetRect1(
    float scale,
    float page_height,
    int orgx,
    int orgy
)
```


### function GetRect2

```java
public int[] GetRect2(
    float scale,
    float page_height,
    int orgx,
    int orgy
)
```


### function SetSel

```java
public void SetSel(
    float x1,
    float y1,
    float x2,
    float y2
)
```


### function GetPage

```java
public Page GetPage()
```


### function SetSelMarkup

```java
public boolean SetSelMarkup(
    int type
)
```


### function GetSelString

```java
public String GetSelString()
```


### function DrawSel

```java
public void DrawSel(
    Canvas canvas,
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
---
title: com.radaee.util.RDRecentItem

---

# com.radaee.util.RDRecentItem





## Public Functions

|                | Name           |
| -------------- | -------------- |
| File | **[RDGetFile](com.radaee.util.RDRecentItem#function-rdgetfile)**() |
| | **[RDRecentItem](com.radaee.util.RDRecentItem#function-rdrecentitem)**(Context ctx, [RDLockerSet](com.radaee.util.RDLockerSet) lset) |
| | **[RDRecentItem](com.radaee.util.RDRecentItem#function-rdrecentitem)**(RDRecentItem src) |
| int | **[RDOpen](com.radaee.util.RDRecentItem#function-rdopen)**([Document](com.radaee.pdf.Document) doc, String password) |
| void | **[RDDelete](com.radaee.util.RDRecentItem#function-rddelete)**() |
| synchronized void | **[RDCancel](com.radaee.util.RDRecentItem#function-rdcancel)**() |
| void | **[UpdateThumb](com.radaee.util.RDRecentItem#function-updatethumb)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[start_render](com.radaee.util.RDRecentItem#function-start-render)**() |
| boolean | **[render](com.radaee.util.RDRecentItem#function-render)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| RelativeLayout | **[m_view](com.radaee.util.RDRecentItem#variable-m-view)**  |
| File | **[m_file](com.radaee.util.RDRecentItem#variable-m-file)**  |
| Bitmap | **[m_thumb](com.radaee.util.RDRecentItem#variable-m-thumb)**  |
| int | **[m_pageno](com.radaee.util.RDRecentItem#variable-m-pageno)**  |
| int | **[m_view_type](com.radaee.util.RDRecentItem#variable-m-view-type)**  |

## Public Functions Documentation

### function RDGetFile

```java
public File RDGetFile()
```


### function RDRecentItem

```java
public RDRecentItem(
    Context ctx,
    RDLockerSet lset
)
```


### function RDRecentItem

```java
public RDRecentItem(
    RDRecentItem src
)
```


### function RDOpen

```java
public int RDOpen(
    Document doc,
    String password
)
```


### function RDDelete

```java
public void RDDelete()
```


### function RDCancel

```java
public synchronized void RDCancel()
```


### function UpdateThumb

```java
public void UpdateThumb()
```


## Protected Functions Documentation

### function start_render

```java
protected void start_render()
```


### function render

```java
protected boolean render()
```


## Protected Attributes Documentation

### variable m_view

```java
RelativeLayout m_view;
```


### variable m_file

```java
File m_file;
```


### variable m_thumb

```java
Bitmap m_thumb;
```


### variable m_pageno

```java
int m_pageno;
```


### variable m_view_type

```java
int m_view_type;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
---
title: com.radaee.util.RDGridItem

---

# com.radaee.util.RDGridItem





Inherits from RecyclerView.ViewHolder

## Public Classes

|                | Name           |
| -------------- | -------------- |
| class | **[RDFileItem](com.radaee.util.RDGridItem.RDFileItem)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDGridItem](com.radaee.util.RDGridItem#function-rdgriditem)**(@NonNull View itemView, [RDLockerSet](com.radaee.util.RDLockerSet) lset) |
| int | **[RDOpen](com.radaee.util.RDGridItem#function-rdopen)**([Document](com.radaee.pdf.Document) doc, String password) |
| String | **[RDGetPath](com.radaee.util.RDGridItem#function-rdgetpath)**() |
| File | **[RDGetFile](com.radaee.util.RDGridItem#function-rdgetfile)**() |
| void | **[HideMore](com.radaee.util.RDGridItem#function-hidemore)**(boolean hide) |
| void | **[UpdateNameAndSize](com.radaee.util.RDGridItem#function-updatenameandsize)**() |
| void | **[UpdateThumb](com.radaee.util.RDGridItem#function-updatethumb)**() |
| synchronized void | **[RDCancel](com.radaee.util.RDGridItem#function-rdcancel)**() |
| void | **[RDDelete](com.radaee.util.RDGridItem#function-rddelete)**() |
| boolean | **[IsDir](com.radaee.util.RDGridItem#function-isdir)**() |
| void | **[Close](com.radaee.util.RDGridItem#function-close)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[start_render](com.radaee.util.RDGridItem#function-start-render)**() |
| boolean | **[render](com.radaee.util.RDGridItem#function-render)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| View | **[m_parent](com.radaee.util.RDGridItem#variable-m-parent)**  |
| [RDFileItem](com.radaee.util.RDGridItem.RDFileItem) | **[m_file](com.radaee.util.RDGridItem#variable-m-file)**  |
| [RDFileItem](com.radaee.util.RDGridItem.RDFileItem) | **[m_render](com.radaee.util.RDGridItem#variable-m-render)**  |
| ImageView | **[m_vThumb](com.radaee.util.RDGridItem#variable-m-vthumb)**  |
| TextView | **[m_vName](com.radaee.util.RDGridItem#variable-m-vname)**  |
| ImageView | **[m_vMore](com.radaee.util.RDGridItem#variable-m-vmore)**  |

## Public Functions Documentation

### function RDGridItem

```java
public RDGridItem(
    @NonNull View itemView,
    RDLockerSet lset
)
```


### function RDOpen

```java
public int RDOpen(
    Document doc,
    String password
)
```


### function RDGetPath

```java
public String RDGetPath()
```


### function RDGetFile

```java
public File RDGetFile()
```


### function HideMore

```java
public void HideMore(
    boolean hide
)
```


### function UpdateNameAndSize

```java
public void UpdateNameAndSize()
```


### function UpdateThumb

```java
public void UpdateThumb()
```


### function RDCancel

```java
public synchronized void RDCancel()
```


### function RDDelete

```java
public void RDDelete()
```


### function IsDir

```java
public boolean IsDir()
```


### function Close

```java
public void Close()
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

### variable m_parent

```java
View m_parent;
```


### variable m_file

```java
RDFileItem m_file;
```


### variable m_render

```java
RDFileItem m_render;
```


### variable m_vThumb

```java
ImageView m_vThumb;
```


### variable m_vName

```java
TextView m_vName;
```


### variable m_vMore

```java
ImageView m_vMore;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
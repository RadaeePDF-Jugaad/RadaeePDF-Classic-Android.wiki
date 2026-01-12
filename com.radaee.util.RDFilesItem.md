---
title: com.radaee.util.RDFilesItem

---

# com.radaee.util.RDFilesItem





## Public Classes

|                | Name           |
| -------------- | -------------- |
| class | **[RDFileItem](com.radaee.util.RDFilesItem.RDFileItem)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDFilesItem](com.radaee.util.RDFilesItem#function-rdfilesitem)**(Context ctx, int ignore, String preffix, [RDLockerSet](com.radaee.util.RDLockerSet) lset, File dir, File[] files, [RDFilesView.OnFilesListener](com.radaee.util.RDFilesView.OnFilesListener) listener) |
| int | **[RDGetFileCount](com.radaee.util.RDFilesItem#function-rdgetfilecount)**() |
| File | **[RDGetFile](com.radaee.util.RDFilesItem#function-rdgetfile)**(int idx) |
| int | **[RDOpen](com.radaee.util.RDFilesItem#function-rdopen)**(int idx, [Document](com.radaee.pdf.Document) doc, String password) |
| int | **[RDDelete](com.radaee.util.RDFilesItem#function-rddelete)**(int idx) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| LinearLayout | **[m_view](com.radaee.util.RDFilesItem#variable-m-view)**  |
| [RDExpView](com.radaee.util.RDExpView) | **[m_thead](com.radaee.util.RDFilesItem#variable-m-thead)**  |
| RelativeLayout | **[m_panel](com.radaee.util.RDFilesItem#variable-m-panel)**  |
| [RDLinearLayout](com.radaee.util.RDLinearLayout) | **[m_list](com.radaee.util.RDFilesItem#variable-m-list)**  |
| File | **[m_dir](com.radaee.util.RDFilesItem#variable-m-dir)**  |
| [RDFileItem](com.radaee.util.RDFilesItem.RDFileItem)[] | **[m_items](com.radaee.util.RDFilesItem#variable-m-items)**  |

## Public Functions Documentation

### function RDFilesItem

```java
public RDFilesItem(
    Context ctx,
    int ignore,
    String preffix,
    RDLockerSet lset,
    File dir,
    File[] files,
    RDFilesView.OnFilesListener listener
)
```


### function RDGetFileCount

```java
public int RDGetFileCount()
```


### function RDGetFile

```java
public File RDGetFile(
    int idx
)
```


### function RDOpen

```java
public int RDOpen(
    int idx,
    Document doc,
    String password
)
```


### function RDDelete

```java
public int RDDelete(
    int idx
)
```


## Protected Attributes Documentation

### variable m_view

```java
LinearLayout m_view;
```


### variable m_thead

```java
RDExpView m_thead;
```


### variable m_panel

```java
RelativeLayout m_panel;
```


### variable m_list

```java
RDLinearLayout m_list;
```


### variable m_dir

```java
File m_dir;
```


### variable m_items

```java
RDFileItem[] m_items;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
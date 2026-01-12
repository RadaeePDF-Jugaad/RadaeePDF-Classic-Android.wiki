---
title: com.radaee.util.RDGridView

---

# com.radaee.util.RDGridView





Inherits from RecyclerView

## Public Classes

|                | Name           |
| -------------- | -------------- |
| class | **[RDGridAdt](com.radaee.util.RDGridView.RDGridAdt)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDGridView](com.radaee.util.RDGridView#function-rdgridview)**(@NonNull Context context, @Nullable AttributeSet attrs) |
| void | **[RDSetRoot](com.radaee.util.RDGridView#function-rdsetroot)**(String path) |
| void | **[RDSetListener](com.radaee.util.RDGridView#function-rdsetlistener)**([RDLockerSet](com.radaee.util.RDLockerSet) lset, [RDGridAdt.OnGridListener](com.radaee.util.RDGridView.RDGridAdt.OnGridListener) listener) |
| String | **[RDGetPath](com.radaee.util.RDGridView#function-rdgetpath)**() |
| void | **[RDFresh](com.radaee.util.RDGridView#function-rdfresh)**() |
| void | **[RDGoUp](com.radaee.util.RDGridView#function-rdgoup)**() |
| void | **[RDClose](com.radaee.util.RDGridView#function-rdclose)**() |
| void | **[RDRemove](com.radaee.util.RDGridView#function-rdremove)**(int pos) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[Init](com.radaee.util.RDGridView#function-init)**(Context ctx) |
| void | **[onSizeChanged](com.radaee.util.RDGridView#function-onsizechanged)**(int w, int h, int oldw, int oldh) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| Bitmap | **[m_def_pdf_icon](com.radaee.util.RDGridView#variable-m-def-pdf-icon)**  |
| Bitmap | **[m_def_dir_icon](com.radaee.util.RDGridView#variable-m-def-dir-icon)**  |

## Public Functions Documentation

### function RDGridView

```java
public RDGridView(
    @NonNull Context context,
    @Nullable AttributeSet attrs
)
```


### function RDSetRoot

```java
public void RDSetRoot(
    String path
)
```


### function RDSetListener

```java
public void RDSetListener(
    RDLockerSet lset,
    RDGridAdt.OnGridListener listener
)
```


### function RDGetPath

```java
public String RDGetPath()
```


### function RDFresh

```java
public void RDFresh()
```


### function RDGoUp

```java
public void RDGoUp()
```


### function RDClose

```java
public void RDClose()
```


### function RDRemove

```java
public void RDRemove(
    int pos
)
```


## Protected Functions Documentation

### function Init

```java
protected static void Init(
    Context ctx
)
```


### function onSizeChanged

```java
protected void onSizeChanged(
    int w,
    int h,
    int oldw,
    int oldh
)
```


## Protected Attributes Documentation

### variable m_def_pdf_icon

```java
static Bitmap m_def_pdf_icon = null;
```


### variable m_def_dir_icon

```java
static Bitmap m_def_dir_icon = null;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
---
title: com.radaee.util.PDFGridItem

---

# com.radaee.util.PDFGridItem





Inherits from LinearLayout

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFGridItem](com.radaee.util.PDFGridItem#function-pdfgriditem)**(Context context, AttributeSet attrs) |
| int | **[open_doc](com.radaee.util.PDFGridItem#function-open-doc)**([Document](com.radaee.pdf.Document) doc, String password) |
| boolean | **[is_dir](com.radaee.util.PDFGridItem#function-is-dir)**() |
| String | **[get_name](com.radaee.util.PDFGridItem#function-get-name)**() |
| String | **[get_path](com.radaee.util.PDFGridItem#function-get-path)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| synchronized void | **[page_set](com.radaee.util.PDFGridItem#function-page-set)**() |
| synchronized void | **[page_destroy](com.radaee.util.PDFGridItem#function-page-destroy)**() |
| void | **[set_dir](com.radaee.util.PDFGridItem#function-set-dir)**(String name, String path) |
| void | **[set_file](com.radaee.util.PDFGridItem#function-set-file)**([PDFGridView.PDFGridThread](com.radaee.util.PDFGridView.PDFGridThread) thread, String name, String path) |
| boolean | **[render](com.radaee.util.PDFGridItem#function-render)**() |

## Public Functions Documentation

### function PDFGridItem

```java
public PDFGridItem(
    Context context,
    AttributeSet attrs
)
```


### function open_doc

```java
public int open_doc(
    Document doc,
    String password
)
```


### function is_dir

```java
public boolean is_dir()
```


### function get_name

```java
public String get_name()
```


### function get_path

```java
public String get_path()
```


## Protected Functions Documentation

### function page_set

```java
protected synchronized void page_set()
```


### function page_destroy

```java
protected synchronized void page_destroy()
```


### function set_dir

```java
protected void set_dir(
    String name,
    String path
)
```


### function set_file

```java
protected void set_file(
    PDFGridView.PDFGridThread thread,
    String name,
    String path
)
```


### function render

```java
protected boolean render()
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
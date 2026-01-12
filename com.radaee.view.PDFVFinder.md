---
title: com.radaee.view.PDFVFinder
summary: Inner class. 

---

# com.radaee.view.PDFVFinder



Inner class.  [More...](#detailed-description)

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFVFinder](com.radaee.view.PDFVFinder#function-pdfvfinder)**() |
| void | **[find_start](com.radaee.view.PDFVFinder#function-find-start)**([Document](com.radaee.pdf.Document) doc, int page_start, String str, boolean match_case, boolean whole) |
| int | **[find_prepare](com.radaee.view.PDFVFinder#function-find-prepare)**(int dir) |
| int | **[find](com.radaee.view.PDFVFinder#function-find)**() |
| float[] | **[find_get_pos](com.radaee.view.PDFVFinder#function-find-get-pos)**() |
| void | **[find_draw](com.radaee.view.PDFVFinder#function-find-draw)**([BMP](com.radaee.pdf.BMP) bmp, [PDFVPage](com.radaee.view.PDFVPage) page, int scrollx, int scrolly) |
| void | **[find_draw_to_dib](com.radaee.view.PDFVFinder#function-find-draw-to-dib)**([DIB](com.radaee.pdf.DIB) dib, [PDFVPage](com.radaee.view.PDFVPage) page, int scrollx, int scrolly) |
| void | **[find_draw](com.radaee.view.PDFVFinder#function-find-draw)**(Canvas canvas, [PDFVPage](com.radaee.view.PDFVPage) page, int scrollx, int scrolly) |
| int | **[find_get_page](com.radaee.view.PDFVFinder#function-find-get-page)**() |
| void | **[find_end](com.radaee.view.PDFVFinder#function-find-end)**() |

## Detailed Description

```java
public class com.radaee.view.PDFVFinder;
```

Inner class. 



 developer should not use this. 

## Protected Functions Documentation

### function PDFVFinder

```java
protected PDFVFinder()
```


### function find_start

```java
protected void find_start(
    Document doc,
    int page_start,
    String str,
    boolean match_case,
    boolean whole
)
```


### function find_prepare

```java
protected int find_prepare(
    int dir
)
```


### function find

```java
protected int find()
```


### function find_get_pos

```java
protected float[] find_get_pos()
```


### function find_draw

```java
protected void find_draw(
    BMP bmp,
    PDFVPage page,
    int scrollx,
    int scrolly
)
```


### function find_draw_to_dib

```java
protected void find_draw_to_dib(
    DIB dib,
    PDFVPage page,
    int scrollx,
    int scrolly
)
```


### function find_draw

```java
protected void find_draw(
    Canvas canvas,
    PDFVPage page,
    int scrollx,
    int scrolly
)
```


### function find_get_page

```java
protected int find_get_page()
```


### function find_end

```java
protected void find_end()
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
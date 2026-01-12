---
title: com.radaee.view.VFinder
summary: Inner class. 

---

# com.radaee.view.VFinder



Inner class.  [More...](#detailed-description)

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[VFinder](com.radaee.view.VFinder#function-vfinder)**() |
| void | **[find_start](com.radaee.view.VFinder#function-find-start)**([Document](com.radaee.pdf.Document) doc, int page_start, String str, boolean match_case, boolean whole) |
| void | **[find_start](com.radaee.view.VFinder#function-find-start)**([Document](com.radaee.pdf.Document) doc, int page_start, String str, boolean match_case, boolean whole, boolean skipBlank) |
| int | **[find_prepare](com.radaee.view.VFinder#function-find-prepare)**(int dir) |
| int | **[find](com.radaee.view.VFinder#function-find)**() |
| float[] | **[find_get_pos](com.radaee.view.VFinder#function-find-get-pos)**() |
| void | **[find_draw](com.radaee.view.VFinder#function-find-draw)**(Canvas canvas, [VPage](com.radaee.view.VPage) page, int scrollx, int scrolly) |
| void | **[find_draw](com.radaee.view.VFinder#function-find-draw)**(Canvas canvas, [GLPage](com.radaee.view.GLPage) page, int scrollx, int scrolly) |
| final int | **[find_get_page](com.radaee.view.VFinder#function-find-get-page)**() |
| void | **[find_end](com.radaee.view.VFinder#function-find-end)**() |

## Detailed Description

```java
public class com.radaee.view.VFinder;
```

Inner class. 



 developer should not use this. 

## Protected Functions Documentation

### function VFinder

```java
protected VFinder()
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


### function find_start

```java
protected void find_start(
    Document doc,
    int page_start,
    String str,
    boolean match_case,
    boolean whole,
    boolean skipBlank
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
    Canvas canvas,
    VPage page,
    int scrollx,
    int scrolly
)
```


### function find_draw

```java
protected void find_draw(
    Canvas canvas,
    GLPage page,
    int scrollx,
    int scrolly
)
```


### function find_get_page

```java
protected final int find_get_page()
```


### function find_end

```java
protected void find_end()
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
---
title: com.radaee.view.PDFLayout.LayoutListener
summary: call-back listener classv 

---

# com.radaee.view.PDFLayout.LayoutListener



call-back listener classv  [More...](#detailed-description)

Inherited by [com.radaee.reader.PDFLayoutView](com.radaee.reader.PDFLayoutView)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[OnPageChanged](com.radaee.view.PDFLayout.LayoutListener#function-onpagechanged)**(int pageno)<br>fired when pageno changed.  |
| void | **[OnPageRendered](com.radaee.view.PDFLayout.LayoutListener#function-onpagerendered)**(int pageno) |
| void | **[OnCacheRendered](com.radaee.view.PDFLayout.LayoutListener#function-oncacherendered)**(int pageno) |
| void | **[OnFound](com.radaee.view.PDFLayout.LayoutListener#function-onfound)**(boolean found)<br>fired when searching end.  |
| void | **[OnPageDisplayed](com.radaee.view.PDFLayout.LayoutListener#function-onpagedisplayed)**(Canvas canvas, [VPage](com.radaee.view.VPage) vpage)<br>fired when a page displayed.  |
| void | **[OnTimer](com.radaee.view.PDFLayout.LayoutListener#function-ontimer)**() |

## Detailed Description

```java
public interface com.radaee.view.PDFLayout.LayoutListener;
```

call-back listener classv 

**Author**: radaee 
## Public Functions Documentation

### function OnPageChanged

```java
public void OnPageChanged(
    int pageno
)
```

fired when pageno changed. 

**Parameters**: 

  * **pageno** pageno.


**Reimplemented by**: [com.radaee.reader.PDFLayoutView.OnPageChanged](com.radaee.reader.PDFLayoutView#function-onpagechanged)


### function OnPageRendered

```java
public void OnPageRendered(
    int pageno
)
```


**Reimplemented by**: [com.radaee.reader.PDFLayoutView.OnPageRendered](com.radaee.reader.PDFLayoutView#function-onpagerendered)


### function OnCacheRendered

```java
public void OnCacheRendered(
    int pageno
)
```


**Reimplemented by**: [com.radaee.reader.PDFLayoutView.OnCacheRendered](com.radaee.reader.PDFLayoutView#function-oncacherendered)


### function OnFound

```java
public void OnFound(
    boolean found
)
```

fired when searching end. 

**Parameters**: 

  * **found** true if found, otherwise pass false. 


**Reimplemented by**: [com.radaee.reader.PDFLayoutView.OnFound](com.radaee.reader.PDFLayoutView#function-onfound)


### function OnPageDisplayed

```java
public void OnPageDisplayed(
    Canvas canvas,
    VPage vpage
)
```

fired when a page displayed. 

**Parameters**: 

  * **canvas** canvas to draw. 
  * **vpage** [VPage](com.radaee.view.VPage) object 


**Reimplemented by**: [com.radaee.reader.PDFLayoutView.OnPageDisplayed](com.radaee.reader.PDFLayoutView#function-onpagedisplayed)


### function OnTimer

```java
public void OnTimer()
```


**Reimplemented by**: [com.radaee.reader.PDFLayoutView.OnTimer](com.radaee.reader.PDFLayoutView#function-ontimer)


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
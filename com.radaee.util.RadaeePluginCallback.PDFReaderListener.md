---
title: com.radaee.util.RadaeePluginCallback.PDFReaderListener
summary: An interface that can help in recognizing some events. 

---

# com.radaee.util.RadaeePluginCallback.PDFReaderListener



An interface that can help in recognizing some events. 

Inherited by [com.radaee.util.RadaeePDFManager](com.radaee.util.RadaeePDFManager)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[willShowReader](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-willshowreader)**() |
| void | **[didShowReader](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-didshowreader)**() |
| void | **[willCloseReader](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-willclosereader)**() |
| void | **[didCloseReader](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-didclosereader)**() |
| void | **[didChangePage](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-didchangepage)**(int pageno) |
| void | **[didSearchTerm](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-didsearchterm)**(String query, boolean found) |
| void | **[onBlankTapped](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-onblanktapped)**(int pageno) |
| void | **[onAnnotTapped](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-onannottapped)**([Page.Annotation](com.radaee.pdf.Page.Annotation) annot) |
| void | **[onDoubleTapped](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-ondoubletapped)**(int pageno, float x, float y) |
| void | **[onLongPressed](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-onlongpressed)**(int pageno, float x, float y) |

## Public Functions Documentation

### function willShowReader

```java
public void willShowReader()
```


**Reimplemented by**: [com.radaee.util.RadaeePDFManager.willShowReader](com.radaee.util.RadaeePDFManager#function-willshowreader)


### function didShowReader

```java
public void didShowReader()
```


**Reimplemented by**: [com.radaee.util.RadaeePDFManager.didShowReader](com.radaee.util.RadaeePDFManager#function-didshowreader)


### function willCloseReader

```java
public void willCloseReader()
```


**Reimplemented by**: [com.radaee.util.RadaeePDFManager.willCloseReader](com.radaee.util.RadaeePDFManager#function-willclosereader)


### function didCloseReader

```java
public void didCloseReader()
```


**Reimplemented by**: [com.radaee.util.RadaeePDFManager.didCloseReader](com.radaee.util.RadaeePDFManager#function-didclosereader)


### function didChangePage

```java
public void didChangePage(
    int pageno
)
```


**Reimplemented by**: [com.radaee.util.RadaeePDFManager.didChangePage](com.radaee.util.RadaeePDFManager#function-didchangepage)


### function didSearchTerm

```java
public void didSearchTerm(
    String query,
    boolean found
)
```


**Reimplemented by**: [com.radaee.util.RadaeePDFManager.didSearchTerm](com.radaee.util.RadaeePDFManager#function-didsearchterm)


### function onBlankTapped

```java
public void onBlankTapped(
    int pageno
)
```


**Reimplemented by**: [com.radaee.util.RadaeePDFManager.onBlankTapped](com.radaee.util.RadaeePDFManager#function-onblanktapped)


### function onAnnotTapped

```java
public void onAnnotTapped(
    Page.Annotation annot
)
```


**Reimplemented by**: [com.radaee.util.RadaeePDFManager.onAnnotTapped](com.radaee.util.RadaeePDFManager#function-onannottapped)


### function onDoubleTapped

```java
public void onDoubleTapped(
    int pageno,
    float x,
    float y
)
```


**Reimplemented by**: [com.radaee.util.RadaeePDFManager.onDoubleTapped](com.radaee.util.RadaeePDFManager#function-ondoubletapped)


### function onLongPressed

```java
public void onLongPressed(
    int pageno,
    float x,
    float y
)
```


**Reimplemented by**: [com.radaee.util.RadaeePDFManager.onLongPressed](com.radaee.util.RadaeePDFManager#function-onlongpressed)


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
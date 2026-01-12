---
title: com.radaee.util.RadaeePluginCallback
summary: A class to manage callbacks between PDF viewer, and calling class. 

---

# com.radaee.util.RadaeePluginCallback



A class to manage callbacks between PDF viewer, and calling class.  [More...](#detailed-description)

## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[PDFReaderListener](com.radaee.util.RadaeePluginCallback.PDFReaderListener)** <br>An interface that can help in recognizing some events.  |
| interface | **[PDFThumbListener](com.radaee.util.RadaeePluginCallback.PDFThumbListener)** <br>An interface that recognizes the thumbnail grid page click event.  |
| interface | **[PDFControllerListener](com.radaee.util.RadaeePluginCallback.PDFControllerListener)** <br>this interface is only used in cordova plugin.  |
| interface | **[PDFActivityListener](com.radaee.util.RadaeePluginCallback.PDFActivityListener)** <br>Interface to help pass events to the Activity.  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| RadaeePluginCallback | **[getInstance](com.radaee.util.RadaeePluginCallback#function-getinstance)**() |
| void | **[setListener](com.radaee.util.RadaeePluginCallback#function-setlistener)**([PDFReaderListener](com.radaee.util.RadaeePluginCallback.PDFReaderListener) listener) |
| void | **[setThumbListener](com.radaee.util.RadaeePluginCallback#function-setthumblistener)**([PDFThumbListener](com.radaee.util.RadaeePluginCallback.PDFThumbListener) listener) |
| void | **[setControllerListener](com.radaee.util.RadaeePluginCallback#function-setcontrollerlistener)**([PDFControllerListener](com.radaee.util.RadaeePluginCallback.PDFControllerListener) listener) |
| void | **[setActivityListener](com.radaee.util.RadaeePluginCallback#function-setactivitylistener)**([PDFActivityListener](com.radaee.util.RadaeePluginCallback.PDFActivityListener) listener) |
| void | **[willShowReader](com.radaee.util.RadaeePluginCallback#function-willshowreader)**() |
| void | **[didShowReader](com.radaee.util.RadaeePluginCallback#function-didshowreader)**() |
| void | **[willCloseReader](com.radaee.util.RadaeePluginCallback#function-willclosereader)**() |
| void | **[didCloseReader](com.radaee.util.RadaeePluginCallback#function-didclosereader)**() |
| void | **[didChangePage](com.radaee.util.RadaeePluginCallback#function-didchangepage)**(int pageno) |
| void | **[didSearchTerm](com.radaee.util.RadaeePluginCallback#function-didsearchterm)**(String query, boolean found) |
| void | **[onBlankTapped](com.radaee.util.RadaeePluginCallback#function-onblanktapped)**(int pageno) |
| void | **[onAnnotTapped](com.radaee.util.RadaeePluginCallback#function-onannottapped)**([Page.Annotation](com.radaee.pdf.Page.Annotation) annot) |
| void | **[onThumbPageClick](com.radaee.util.RadaeePluginCallback#function-onthumbpageclick)**(int pageno) |
| void | **[onDoubleTapped](com.radaee.util.RadaeePluginCallback#function-ondoubletapped)**(int pageno, float x, float y) |
| void | **[onLongPressed](com.radaee.util.RadaeePluginCallback#function-onlongpressed)**(int pageno, float x, float y) |
| void | **[onSetIconsBGColor](com.radaee.util.RadaeePluginCallback#function-onseticonsbgcolor)**(int color) |
| void | **[onSetToolbarBGColor](com.radaee.util.RadaeePluginCallback#function-onsettoolbarbgcolor)**(int color) |
| void | **[onSetImmersive](com.radaee.util.RadaeePluginCallback#function-onsetimmersive)**(boolean immersive) |
| String | **[onGetJsonFormFields](com.radaee.util.RadaeePluginCallback#function-ongetjsonformfields)**() |
| String | **[onGetJsonFormFieldsAtPage](com.radaee.util.RadaeePluginCallback#function-ongetjsonformfieldsatpage)**(int pageno) |
| String | **[onSetFormFieldsWithJSON](com.radaee.util.RadaeePluginCallback#function-onsetformfieldswithjson)**(String json) |
| int | **[onGetPageCount](com.radaee.util.RadaeePluginCallback#function-ongetpagecount)**() |
| String | **[onGetPageText](com.radaee.util.RadaeePluginCallback#function-ongetpagetext)**(int pageno) |
| boolean | **[onEncryptDocAs](com.radaee.util.RadaeePluginCallback#function-onencryptdocas)**(String dst, String upswd, String opswd, int perm, int method, byte[] id) |
| boolean | **[onAddAnnotAttachment](com.radaee.util.RadaeePluginCallback#function-onaddannotattachment)**(String attachmentPath) |
| String | **[renderAnnotToFile](com.radaee.util.RadaeePluginCallback#function-renderannottofile)**(int page, int annotIndex, String renderPath, int bitmapWidth, int bitmapHeight) |
| boolean | **[flatAnnotAtPage](com.radaee.util.RadaeePluginCallback#function-flatannotatpage)**(int page) |
| boolean | **[flatAnnots](com.radaee.util.RadaeePluginCallback#function-flatannots)**() |
| boolean | **[saveDocumentToPath](com.radaee.util.RadaeePluginCallback#function-savedocumenttopath)**(String path, String pswd) |
| void | **[closeReader](com.radaee.util.RadaeePluginCallback#function-closereader)**() |
| String | **[onGetTextAnnotationDetails](com.radaee.util.RadaeePluginCallback#function-ongettextannotationdetails)**(int page) |
| String | **[onGetMarkupAnnotationDetails](com.radaee.util.RadaeePluginCallback#function-ongetmarkupannotationdetails)**(int page) |
| int | **[onGetCharIndex](com.radaee.util.RadaeePluginCallback#function-ongetcharindex)**(int page, float x, float y) |
| void | **[onAddTextAnnotation](com.radaee.util.RadaeePluginCallback#function-onaddtextannotation)**(int page, float x, float y, String text, String subject) |
| void | **[onAddMarkupAnnotation](com.radaee.util.RadaeePluginCallback#function-onaddmarkupannotation)**(int page, int type, int index1, int index2) |
| String | **[onGetPDFCoordinates](com.radaee.util.RadaeePluginCallback#function-ongetpdfcoordinates)**(int x, int y) |
| String | **[onGetScreenCoordinates](com.radaee.util.RadaeePluginCallback#function-ongetscreencoordinates)**(int pageno, float x, float y) |
| String | **[onGetScreenRect](com.radaee.util.RadaeePluginCallback#function-ongetscreenrect)**(int pageno, float left, float top, float right, float bottom) |
| String | **[onGetPDFRect](com.radaee.util.RadaeePluginCallback#function-ongetpdfrect)**(int left, int top, int right, int bottom) |

## Detailed Description

```java
public class com.radaee.util.RadaeePluginCallback;
```

A class to manage callbacks between PDF viewer, and calling class. 

**Author**: Nermeen created on 23/01/2017. 

Your class should implement [PDFReaderListener](com.radaee.util.RadaeePluginCallback.PDFReaderListener) to receive its events.

## Public Functions Documentation

### function getInstance

```java
public static RadaeePluginCallback getInstance()
```


### function setListener

```java
public void setListener(
    PDFReaderListener listener
)
```


### function setThumbListener

```java
public void setThumbListener(
    PDFThumbListener listener
)
```


### function setControllerListener

```java
public void setControllerListener(
    PDFControllerListener listener
)
```


### function setActivityListener

```java
public void setActivityListener(
    PDFActivityListener listener
)
```


### function willShowReader

```java
public void willShowReader()
```


### function didShowReader

```java
public void didShowReader()
```


### function willCloseReader

```java
public void willCloseReader()
```


### function didCloseReader

```java
public void didCloseReader()
```


### function didChangePage

```java
public void didChangePage(
    int pageno
)
```


### function didSearchTerm

```java
public void didSearchTerm(
    String query,
    boolean found
)
```


### function onBlankTapped

```java
public void onBlankTapped(
    int pageno
)
```


### function onAnnotTapped

```java
public void onAnnotTapped(
    Page.Annotation annot
)
```


### function onThumbPageClick

```java
public void onThumbPageClick(
    int pageno
)
```


### function onDoubleTapped

```java
public void onDoubleTapped(
    int pageno,
    float x,
    float y
)
```


### function onLongPressed

```java
public void onLongPressed(
    int pageno,
    float x,
    float y
)
```


### function onSetIconsBGColor

```java
public void onSetIconsBGColor(
    int color
)
```


### function onSetToolbarBGColor

```java
public void onSetToolbarBGColor(
    int color
)
```


### function onSetImmersive

```java
public void onSetImmersive(
    boolean immersive
)
```


### function onGetJsonFormFields

```java
public String onGetJsonFormFields()
```


### function onGetJsonFormFieldsAtPage

```java
public String onGetJsonFormFieldsAtPage(
    int pageno
)
```


### function onSetFormFieldsWithJSON

```java
public String onSetFormFieldsWithJSON(
    String json
)
```


### function onGetPageCount

```java
public int onGetPageCount()
```


### function onGetPageText

```java
public String onGetPageText(
    int pageno
)
```


### function onEncryptDocAs

```java
public boolean onEncryptDocAs(
    String dst,
    String upswd,
    String opswd,
    int perm,
    int method,
    byte[] id
)
```


### function onAddAnnotAttachment

```java
public boolean onAddAnnotAttachment(
    String attachmentPath
)
```


### function renderAnnotToFile

```java
public String renderAnnotToFile(
    int page,
    int annotIndex,
    String renderPath,
    int bitmapWidth,
    int bitmapHeight
)
```


### function flatAnnotAtPage

```java
public boolean flatAnnotAtPage(
    int page
)
```


### function flatAnnots

```java
public boolean flatAnnots()
```


### function saveDocumentToPath

```java
public boolean saveDocumentToPath(
    String path,
    String pswd
)
```


### function closeReader

```java
public void closeReader()
```


### function onGetTextAnnotationDetails

```java
public String onGetTextAnnotationDetails(
    int page
)
```


### function onGetMarkupAnnotationDetails

```java
public String onGetMarkupAnnotationDetails(
    int page
)
```


### function onGetCharIndex

```java
public int onGetCharIndex(
    int page,
    float x,
    float y
)
```


### function onAddTextAnnotation

```java
public void onAddTextAnnotation(
    int page,
    float x,
    float y,
    String text,
    String subject
)
```


### function onAddMarkupAnnotation

```java
public void onAddMarkupAnnotation(
    int page,
    int type,
    int index1,
    int index2
)
```


### function onGetPDFCoordinates

```java
public String onGetPDFCoordinates(
    int x,
    int y
)
```


### function onGetScreenCoordinates

```java
public String onGetScreenCoordinates(
    int pageno,
    float x,
    float y
)
```


### function onGetScreenRect

```java
public String onGetScreenRect(
    int pageno,
    float left,
    float top,
    float right,
    float bottom
)
```


### function onGetPDFRect

```java
public String onGetPDFRect(
    int left,
    int top,
    int right,
    int bottom
)
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
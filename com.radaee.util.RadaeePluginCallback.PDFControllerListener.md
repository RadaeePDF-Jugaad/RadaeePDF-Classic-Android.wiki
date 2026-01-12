---
title: com.radaee.util.RadaeePluginCallback.PDFControllerListener
summary: this interface is only used in cordova plugin. 

---

# com.radaee.util.RadaeePluginCallback.PDFControllerListener



this interface is only used in cordova plugin.  [More...](#detailed-description)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| int | **[onGetPageCount](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-ongetpagecount)**() |
| void | **[onSetIconsBGColor](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-onseticonsbgcolor)**(int color) |
| void | **[onSetToolbarBGColor](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-onsettoolbarbgcolor)**(int color) |
| void | **[onSetImmersive](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-onsetimmersive)**(boolean immersive) |
| String | **[onGetPageText](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-ongetpagetext)**(int pageno) |
| String | **[onGetJsonFormFields](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-ongetjsonformfields)**() |
| String | **[onGetJsonFormFieldsAtPage](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-ongetjsonformfieldsatpage)**(int pageno) |
| String | **[onSetFormFieldsWithJSON](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-onsetformfieldswithjson)**(String json) |
| boolean | **[onAddAnnotAttachment](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-onaddannotattachment)**(String attachmentPath) |
| boolean | **[onEncryptDocAs](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-onencryptdocas)**(String dst, String upswd, String opswd, int perm, int method, byte[] id) |
| String | **[renderAnnotToFile](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-renderannottofile)**(int page, int annotIndex, String renderPath, int bitmapWidth, int bitmapHeight) |
| boolean | **[flatAnnotAtPage](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-flatannotatpage)**(int page) |
| boolean | **[flatAnnots](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-flatannots)**() |
| boolean | **[saveDocumentToPath](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-savedocumenttopath)**(String path, String pswd) |
| String | **[onGetTextAnnotationDetails](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-ongettextannotationdetails)**(int page) |
| String | **[onGetMarkupAnnotationDetails](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-ongetmarkupannotationdetails)**(int page) |
| int | **[onGetCharIndex](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-ongetcharindex)**(int page, float x, float y) |
| void | **[onAddTextAnnotation](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-onaddtextannotation)**(int page, float x, float y, String text, String subject) |
| void | **[onAddMarkupAnnotation](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-onaddmarkupannotation)**(int page, int type, int index1, int index2) |
| String | **[onGetPDFCoordinates](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-ongetpdfcoordinates)**(int x, int y) |
| String | **[onGetScreenCoordinates](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-ongetscreencoordinates)**(int pageno, float x, float y) |
| String | **[onGetScreenRect](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-ongetscreenrect)**(int pageno, float left, float top, float right, float bottom) |
| String | **[onGetPDFRect](com.radaee.util.RadaeePluginCallback.PDFControllerListener#function-ongetpdfrect)**(int left, int top, int right, int bottom) |

## Detailed Description

```java
public interface com.radaee.util.RadaeePluginCallback.PDFControllerListener;
```

this interface is only used in cordova plugin. 

Interface to help pass events to the PDFViewController 

## Public Functions Documentation

### function onGetPageCount

```java
public int onGetPageCount()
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


### function onGetPageText

```java
public String onGetPageText(
    int pageno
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


### function onAddAnnotAttachment

```java
public boolean onAddAnnotAttachment(
    String attachmentPath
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
---
title: com.radaee.util.CommonUtil

---

# com.radaee.util.CommonUtil



 [More...](#detailed-description)

## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[PDFMetaCallback](com.radaee.util.CommonUtil.PDFMetaCallback)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| boolean | **[nigthMode](com.radaee.util.CommonUtil#function-nigthmode)**(Context context) |
| void | **[copyFiletoExternalStorage](com.radaee.util.CommonUtil#function-copyfiletoexternalstorage)**(int resourceId, String resourceName, Context context) |
| String | **[getThumbName](com.radaee.util.CommonUtil#function-getthumbname)**(String path) |
| Bitmap | **[loadThumb](com.radaee.util.CommonUtil#function-loadthumb)**(File pictureFile) |
| void | **[saveThumb](com.radaee.util.CommonUtil#function-savethumb)**(Bitmap image, File pictureFile) |
| String | **[md5](com.radaee.util.CommonUtil#function-md5)**(byte[] input) |
| JSONObject | **[constructPageJsonFormFields](com.radaee.util.CommonUtil#function-constructpagejsonformfields)**([Page](com.radaee.pdf.Page) mPage, int index) |
| void | **[parsePageJsonFormFields](com.radaee.util.CommonUtil#function-parsepagejsonformfields)**(JSONObject pageJson, [Document](com.radaee.pdf.Document) document) |
| void | **[showPDFOutlines](com.radaee.util.CommonUtil#function-showpdfoutlines)**(final [ILayoutView](com.radaee.view.ILayoutView) mPdfLayoutView, Context mContext) |
| void | **[showPDFMeta](com.radaee.util.CommonUtil#function-showpdfmeta)**(final [ILayoutView](com.radaee.view.ILayoutView) mPdfLayoutView, Context mContext, [PDFMetaCallback](com.radaee.util.CommonUtil.PDFMetaCallback) callback) |
| void | **[checkAnnotAdvancedProp](com.radaee.util.CommonUtil#function-checkannotadvancedprop)**([Document](com.radaee.pdf.Document) mDocument, [Page.Annotation](com.radaee.pdf.Page.Annotation) annot) |
| String | **[getPageText](com.radaee.util.CommonUtil#function-getpagetext)**([Document](com.radaee.pdf.Document) mDocument, int pageIndex) |
| String | **[getCurrentDate](com.radaee.util.CommonUtil#function-getcurrentdate)**() |
| boolean | **[signField](com.radaee.util.CommonUtil#function-signfield)**([Document](com.radaee.pdf.Document) document, String field_name, Bitmap image)<br>it is fake sign method(graphic sign only), if you want a real sign feature, please using Annotation.SignField()  |
| boolean | **[signField](com.radaee.util.CommonUtil#function-signfield)**([Document](com.radaee.pdf.Document) document, [Page.Annotation](com.radaee.pdf.Page.Annotation) annot, Bitmap image)<br>it is fake sign method(graphic sign only), if you want a real sign feature, please using Annotation.SignField()  |
| [Document.DocForm](com.radaee.pdf.Document.DocForm) | **[createImageForm](com.radaee.util.CommonUtil#function-createimageform)**([Document](com.radaee.pdf.Document) document, Bitmap image, float width, float height)<br>create DocForm object from image, and scale image to (width, height)  |
| boolean | **[isFieldGraphicallySigned](com.radaee.util.CommonUtil#function-isfieldgraphicallysigned)**([Page.Annotation](com.radaee.pdf.Page.Annotation) signAnnot) |
| String | **[renderAnnotToFile](com.radaee.util.CommonUtil#function-renderannottofile)**([Document](com.radaee.pdf.Document) document, int pageno, int annotIndex, String renderPath, int bitmapWidth, int bitmapHeight) |

## Detailed Description

```java
public class com.radaee.util.CommonUtil;
```


**Author**: Davide created on 15/01/2016. 

```
    modified on 23/11/2016
    Adding new utils methods.
```
## Public Functions Documentation

### function nigthMode

```java
public static boolean nigthMode(
    Context context
)
```


### function copyFiletoExternalStorage

```java
public static void copyFiletoExternalStorage(
    int resourceId,
    String resourceName,
    Context context
)
```


### function getThumbName

```java
public static String getThumbName(
    String path
)
```


### function loadThumb

```java
public static Bitmap loadThumb(
    File pictureFile
)
```


### function saveThumb

```java
public static void saveThumb(
    Bitmap image,
    File pictureFile
)
```


### function md5

```java
public static String md5(
    byte[] input
)
```


### function constructPageJsonFormFields

```java
public static JSONObject constructPageJsonFormFields(
    Page mPage,
    int index
)
```


### function parsePageJsonFormFields

```java
public static void parsePageJsonFormFields(
    JSONObject pageJson,
    Document document
)
```


### function showPDFOutlines

```java
public static void showPDFOutlines(
    final ILayoutView mPdfLayoutView,
    Context mContext
)
```


### function showPDFMeta

```java
public static void showPDFMeta(
    final ILayoutView mPdfLayoutView,
    Context mContext,
    PDFMetaCallback callback
)
```


### function checkAnnotAdvancedProp

```java
public static void checkAnnotAdvancedProp(
    Document mDocument,
    Page.Annotation annot
)
```


### function getPageText

```java
public static String getPageText(
    Document mDocument,
    int pageIndex
)
```


### function getCurrentDate

```java
public static String getCurrentDate()
```


**Return**: DateTime String object

 format as (D:YYYYMMDDHHmmSSOHH'mm') where:

 YYYY is the year

 MM is the month

 DD is the day (01–31)

 HH is the hour (00–23)

 mm is the minute (00–59)

 SS is the second (00–59)

 O is the relationship of local time to Universal Time (UT), denoted by one of the characters +, −, or Z (see below)

 HH followed by ' is the absolute value of the offset from UT in hours (00–23)

 mm followed by ' is the absolute value of the offset from UT in minutes (00–59)

 more details see PDF-Reference-1.7 section 3.8.3 

### function signField

```java
public static boolean signField(
    Document document,
    String field_name,
    Bitmap image
)
```

it is fake sign method(graphic sign only), if you want a real sign feature, please using Annotation.SignField() 

**Parameters**: 

  * **document** document object 
  * **field_name** field name of unsigned signature field. 
  * **image** Bitmap object. 


**Return**: true or false. 

### function signField

```java
public static boolean signField(
    Document document,
    Page.Annotation annot,
    Bitmap image
)
```

it is fake sign method(graphic sign only), if you want a real sign feature, please using Annotation.SignField() 

**Parameters**: 

  * **document** document object 
  * **annot** annotation object of unsigned signature field. 
  * **image** Bitmap object. 


**Return**: true or false. 

### function createImageForm

```java
public static Document.DocForm createImageForm(
    Document document,
    Bitmap image,
    float width,
    float height
)
```

create DocForm object from image, and scale image to (width, height) 

**Parameters**: 

  * **document** [Document](com.radaee.pdf.Document) object 
  * **image** bitmap object. 
  * **width** form width 
  * **height** form height 


**Return**: DocForm object. 

### function isFieldGraphicallySigned

```java
public static boolean isFieldGraphicallySigned(
    Page.Annotation signAnnot
)
```


### function renderAnnotToFile

```java
public static String renderAnnotToFile(
    Document document,
    int pageno,
    int annotIndex,
    String renderPath,
    int bitmapWidth,
    int bitmapHeight
)
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
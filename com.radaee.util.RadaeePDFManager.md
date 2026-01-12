---
title: com.radaee.util.RadaeePDFManager
summary: A class that can be used by depending modules, to facilitate the PDF Viewer usage. 

---

# com.radaee.util.RadaeePDFManager



A class that can be used by depending modules, to facilitate the PDF Viewer usage.  [More...](#detailed-description)

Inherits from [com.radaee.util.RadaeePluginCallback.PDFReaderListener](com.radaee.util.RadaeePluginCallback.PDFReaderListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RadaeePDFManager](com.radaee.util.RadaeePDFManager#function-radaeepdfmanager)**() |
| | **[RadaeePDFManager](com.radaee.util.RadaeePDFManager#function-radaeepdfmanager)**([RadaeePluginCallback.PDFReaderListener](com.radaee.util.RadaeePluginCallback.PDFReaderListener) listener) |
| boolean | **[activateLicense](com.radaee.util.RadaeePDFManager#function-activatelicense)**(Context context, String key)<br>Activates the SDK license.  |
| void | **[show](com.radaee.util.RadaeePDFManager#function-show)**(Context context, String url, String password)<br>Opens the passed file and shows the PDF reader.  |
| void | **[show](com.radaee.util.RadaeePDFManager#function-show)**(Context context, String url, String password, boolean readOnlyMode, boolean automaticSave, int gotoPage, String bmpFormat, String author, int layoutType)<br>Opens the passed file and shows the PDF reader.  |
| void | **[openFromAssets](com.radaee.util.RadaeePDFManager#function-openfromassets)**(Context context, String path, String password)<br>Opens the passed assets file and shows the PDF reader.  |
| void | **[openFromAssets](com.radaee.util.RadaeePDFManager#function-openfromassets)**(Context context, String path, String password, String bmpFormat)<br>Opens the passed assets file and shows the PDF reader.  |
| void | **[openFromPath](com.radaee.util.RadaeePDFManager#function-openfrompath)**(Context context, String path, String password, int layoutType)<br>Opens the passed file and shows the PDF reader.  |
| void | **[setReaderViewMode](com.radaee.util.RadaeePDFManager#function-setreaderviewmode)**(int viewMode)<br>Changes the Reader's view mode Should be called before show, open methods.  |
| void | **[setReaderBGColor](com.radaee.util.RadaeePDFManager#function-setreaderbgcolor)**(int color)<br>Changes the reader's view background color.  |
| void | **[setThumbnailBGColor](com.radaee.util.RadaeePDFManager#function-setthumbnailbgcolor)**(int color)<br>Changes the thumbnail's view background color.  |
| void | **[setThumbHeight](com.radaee.util.RadaeePDFManager#function-setthumbheight)**(int height)<br>Changes the height of the thumbnail view.  |
| void | **[setDebugMode](com.radaee.util.RadaeePDFManager#function-setdebugmode)**(boolean debugMode)<br>Sets the debug mode in [Global](com.radaee.pdf.Global) Should be called before show, open methods.  |
| void | **[setFirstPageCover](com.radaee.util.RadaeePDFManager#function-setfirstpagecover)**(boolean firstPageCover)<br>Sets if the first page should be rendered as cover or dual Should be called before show, open methods.  |
| void | **[setLayoutType](com.radaee.util.RadaeePDFManager#function-setlayouttype)**(int layoutType)<br>determine the type of the layout to be used for rendering, (GPU or CPU) based layout  |
| int | **[getPageNumber](com.radaee.util.RadaeePDFManager#function-getpagenumber)**()<br>Gets the current page index, in case of dual it will return the page on the left.  |
| void | **[setIconsBGColor](com.radaee.util.RadaeePDFManager#function-seticonsbgcolor)**(int color)<br>Changes the color of the reader toolbar's icons.  |
| void | **[setTitleBGColor](com.radaee.util.RadaeePDFManager#function-settitlebgcolor)**(int color)<br>Changes the color of the reader's toolbar.  |
| void | **[setImmersive](com.radaee.util.RadaeePDFManager#function-setimmersive)**(boolean immersive)<br>show/hide toolbar and thumbnails slider  |
| String | **[getJsonFormFields](com.radaee.util.RadaeePDFManager#function-getjsonformfields)**()<br>Returns a json object that contains all the document form fields dictionary.  |
| String | **[getJsonFormFieldsAtPage](com.radaee.util.RadaeePDFManager#function-getjsonformfieldsatpage)**(int pageno)<br>Returns a json object that contains a specific page's form fields dictionary.  |
| String | **[setFormFieldsWithJSON](com.radaee.util.RadaeePDFManager#function-setformfieldswithjson)**(String json)<br>Using the passed json, you can set the value of form fields like: Text fields, checkbox, combo, radio buttons.  |
| int | **[getPageCount](com.radaee.util.RadaeePDFManager#function-getpagecount)**()<br>Returns document's pages count.  |
| String | **[extractTextFromPage](com.radaee.util.RadaeePDFManager#function-extracttextfrompage)**(int page)<br>extract the text content of the given page  |
| String | **[encryptDocAs](com.radaee.util.RadaeePDFManager#function-encryptdocas)**(String dst, String upswd, String opswd, int perm, int method, String id)<br>encrypt document and save into another file.  |
| String | **[addToBookmarks](com.radaee.util.RadaeePDFManager#function-addtobookmarks)**(Context mContext, String filePath, int page, String bookmarkLabel)<br>Adds the given page to the bookmarks.  |
| boolean | **[removeBookmark](com.radaee.util.RadaeePDFManager#function-removebookmark)**(int page, String filePath)<br>Removes the given page from bookmarks.  |
| String | **[getBookmarksAsJson](com.radaee.util.RadaeePDFManager#function-getbookmarksasjson)**(String filePath)<br>returns a list of bookmarked pages in json format  |
| boolean | **[addAnnotAttachment](com.radaee.util.RadaeePDFManager#function-addannotattachment)**(String attachmentPath)<br>add a file as an attachment.  |
| String | **[getTextAnnotationDetails](com.radaee.util.RadaeePDFManager#function-gettextannotationdetails)**(int page) |
| String | **[getMarkupAnnotationDetails](com.radaee.util.RadaeePDFManager#function-getmarkupannotationdetails)**(int page) |
| int | **[getCharIndex](com.radaee.util.RadaeePDFManager#function-getcharindex)**(int page, float x, float y) |
| void | **[addTextAnnotation](com.radaee.util.RadaeePDFManager#function-addtextannotation)**(int page, float x, float y, String text, String subject) |
| void | **[addMarkupAnnotation](com.radaee.util.RadaeePDFManager#function-addmarkupannotation)**(int page, int type, int index1, int index2) |
| String | **[getPDFCoordinates](com.radaee.util.RadaeePDFManager#function-getpdfcoordinates)**(int x, int y) |
| String | **[getScreenCoordinates](com.radaee.util.RadaeePDFManager#function-getscreencoordinates)**(int pageno, float x, float y) |
| String | **[getPDFRect](com.radaee.util.RadaeePDFManager#function-getpdfrect)**(int left, int top, int right, int bottom) |
| String | **[getScreenRect](com.radaee.util.RadaeePDFManager#function-getscreenrect)**(int pageno, float left, float top, float right, float bottom) |
| String | **[renderAnnotToFile](com.radaee.util.RadaeePDFManager#function-renderannottofile)**(int page, int annotIndex, String renderPath, int bitmapWidth, int bitmapHeight)<br>Render annot to a bitmap, and save it to the given path.  |
| boolean | **[flatAnnotAtPage](com.radaee.util.RadaeePDFManager#function-flatannotatpage)**(int page) |
| boolean | **[flatAnnots](com.radaee.util.RadaeePDFManager#function-flatannots)**() |
| boolean | **[saveDocumentToPath](com.radaee.util.RadaeePDFManager#function-savedocumenttopath)**(String path, String pswd) |
| boolean | **[saveDocumentToPath](com.radaee.util.RadaeePDFManager#function-savedocumenttopath)**(String path) |
| void | **[closeReader](com.radaee.util.RadaeePDFManager#function-closereader)**() |
| void | **[willShowReader](com.radaee.util.RadaeePDFManager#function-willshowreader)**() |
| void | **[didShowReader](com.radaee.util.RadaeePDFManager#function-didshowreader)**() |
| void | **[willCloseReader](com.radaee.util.RadaeePDFManager#function-willclosereader)**() |
| void | **[didCloseReader](com.radaee.util.RadaeePDFManager#function-didclosereader)**() |
| void | **[didChangePage](com.radaee.util.RadaeePDFManager#function-didchangepage)**(int pageno) |
| void | **[didSearchTerm](com.radaee.util.RadaeePDFManager#function-didsearchterm)**(String query, boolean found) |
| void | **[onBlankTapped](com.radaee.util.RadaeePDFManager#function-onblanktapped)**(int pageno) |
| void | **[onAnnotTapped](com.radaee.util.RadaeePDFManager#function-onannottapped)**([Page.Annotation](com.radaee.pdf.Page.Annotation) annot) |
| void | **[onDoubleTapped](com.radaee.util.RadaeePDFManager#function-ondoubletapped)**(int pageno, float x, float y) |
| void | **[onLongPressed](com.radaee.util.RadaeePDFManager#function-onlongpressed)**(int pageno, float x, float y) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| final int | **[GPU_BASED_LAYOUT](com.radaee.util.RadaeePDFManager#variable-gpu-based-layout)**  |
| final int | **[CPU_BASED_LAYOUT](com.radaee.util.RadaeePDFManager#variable-cpu-based-layout)**  |
| boolean | **[sHideSaveButton](com.radaee.util.RadaeePDFManager#variable-shidesavebutton)**  |
| boolean | **[sHideMoreButton](com.radaee.util.RadaeePDFManager#variable-shidemorebutton)**  |
| boolean | **[sHideUndoButton](com.radaee.util.RadaeePDFManager#variable-shideundobutton)**  |
| boolean | **[sHideRedoButton](com.radaee.util.RadaeePDFManager#variable-shideredobutton)**  |
| boolean | **[sHideShareButton](com.radaee.util.RadaeePDFManager#variable-shidesharebutton)**  |
| boolean | **[sHidePrintButton](com.radaee.util.RadaeePDFManager#variable-shideprintbutton)**  |
| boolean | **[sHideAnnotButton](com.radaee.util.RadaeePDFManager#variable-shideannotbutton)**  |
| boolean | **[sHideSelectButton](com.radaee.util.RadaeePDFManager#variable-shideselectbutton)**  |
| boolean | **[sHideSearchButton](com.radaee.util.RadaeePDFManager#variable-shidesearchbutton)**  |
| boolean | **[sHideOutlineButton](com.radaee.util.RadaeePDFManager#variable-shideoutlinebutton)**  |
| boolean | **[sHideViewModeButton](com.radaee.util.RadaeePDFManager#variable-shideviewmodebutton)**  |
| boolean | **[sHideAddBookmarkButton](com.radaee.util.RadaeePDFManager#variable-shideaddbookmarkbutton)**  |
| boolean | **[sHideShowBookmarksButton](com.radaee.util.RadaeePDFManager#variable-shideshowbookmarksbutton)**  |

## Detailed Description

```java
public class com.radaee.util.RadaeePDFManager;
```

A class that can be used by depending modules, to facilitate the PDF Viewer usage. 

**Author**: Nermeen created on 30/01/2017. 
## Public Functions Documentation

### function RadaeePDFManager

```java
public RadaeePDFManager()
```


### function RadaeePDFManager

```java
public RadaeePDFManager(
    RadaeePluginCallback.PDFReaderListener listener
)
```


### function activateLicense

```java
public boolean activateLicense(
    Context context,
    String key
)
```

Activates the SDK license. 

**Parameters**: 

  * **context** Context object must be derived from CoontextWrapper 
  * **key** the license activation key 


**Return**: true if the license was activated correctly, false otherwise 

Should be called before show, open methods


### function show

```java
public void show(
    Context context,
    String url,
    String password
)
```

Opens the passed file and shows the PDF reader. 

**Parameters**: 

  * **context** the current context. 
  * **url** the url can be remote (starts with http/https), or local 
  * **password** the pdf's password, if no password, pass empty string 


### function show

```java
public void show(
    Context context,
    String url,
    String password,
    boolean readOnlyMode,
    boolean automaticSave,
    int gotoPage,
    String bmpFormat,
    String author,
    int layoutType
)
```

Opens the passed file and shows the PDF reader. 

**Parameters**: 

  * **context** the current context. 
  * **url** the url can be remote (starts with http/https), or local 
  * **password** the pdf's password, if no password, pass empty string 
  * **readOnlyMode** if true, the document will be opened in read-only mode 
  * **automaticSave** if true, the modifications will be saved automatically, else a requester to save will be shown 
  * **gotoPage** if greater than 0, the reader will render directly the passed page (0-index: from 0 to [Document.GetPageCount](com.radaee.pdf.Document#function-getpagecount) - 1) 
  * **bmpFormat** bmp format, can be RGB_565 or ARGB_4444, default is ALPHA_8 
  * **author** if not empty, it will be used to set annotations' author during creation. 
  * **layoutType** determine the type of the layout to be used for rendering, (GPU or CPU) based layout, GPU_BASED_LAYOUT:0 (OpenGL), CPU_BASED_LAYOUT:1 


### function openFromAssets

```java
public void openFromAssets(
    Context context,
    String path,
    String password
)
```

Opens the passed assets file and shows the PDF reader. 

**Parameters**: 

  * **context** the current context. 
  * **path** the asset name/path 
  * **password** the pdf's password, if no password, pass empty string 


### function openFromAssets

```java
public void openFromAssets(
    Context context,
    String path,
    String password,
    String bmpFormat
)
```

Opens the passed assets file and shows the PDF reader. 

**Parameters**: 

  * **context** the current context. 
  * **path** the asset name/path 
  * **password** the pdf's password, if no password, pass empty string 
  * **bmpFormat** bmp format, can be RGB_565 or ARGB_4444, default is ALPHA_8 


### function openFromPath

```java
public void openFromPath(
    Context context,
    String path,
    String password,
    int layoutType
)
```

Opens the passed file and shows the PDF reader. 

**Parameters**: 

  * **context** the current context. 
  * **path** the pdf file path 
  * **password** the pdf's password, if no password, pass empty string 
  * **layoutType** determine the type of the layout to be used for rendering, (GPU or CPU) based layout, GPU_BASED_LAYOUT:0 (OpenGL), CPU_BASED_LAYOUT:1 


### function setReaderViewMode

```java
public void setReaderViewMode(
    int viewMode
)
```

Changes the Reader's view mode Should be called before show, open methods. 

**Parameters**: 

  * **viewMode** 0:vertical 3:single 4:dual 6:Dual with cover(1st page single) 


### function setReaderBGColor

```java
public void setReaderBGColor(
    int color
)
```

Changes the reader's view background color. 

**Parameters**: 

  * **color** format as 0xAARRGGBB 


Should be called before show, open methods


### function setThumbnailBGColor

```java
public void setThumbnailBGColor(
    int color
)
```

Changes the thumbnail's view background color. 

**Parameters**: 

  * **color** format as 0xAARRGGBB 


Should be called before show, open methods


### function setThumbHeight

```java
public void setThumbHeight(
    int height
)
```

Changes the height of the thumbnail view. 

**Parameters**: 

  * **height** height in dp, i.e. 100 = 100dp 


Should be called before show, open methods


### function setDebugMode

```java
public void setDebugMode(
    boolean debugMode
)
```

Sets the debug mode in [Global](com.radaee.pdf.Global) Should be called before show, open methods. 

**Parameters**: 

  * **debugMode** if true you will see (available memory debug message) 


### function setFirstPageCover

```java
public void setFirstPageCover(
    boolean firstPageCover
)
```

Sets if the first page should be rendered as cover or dual Should be called before show, open methods. 

**Parameters**: 

  * **firstPageCover** if true the first page will be single, if false it will be dual (same as view_mode = 4) 


### function setLayoutType

```java
public void setLayoutType(
    int layoutType
)
```

determine the type of the layout to be used for rendering, (GPU or CPU) based layout 

**Parameters**: 

  * **layoutType** GPU_BASED_LAYOUT:0 (OpenGL), CPU_BASED_LAYOUT:1 


### function getPageNumber

```java
public int getPageNumber()
```

Gets the current page index, in case of dual it will return the page on the left. 

**Return**: the current page index (0-based), -1 otherwise 

### function setIconsBGColor

```java
public void setIconsBGColor(
    int color
)
```

Changes the color of the reader toolbar's icons. 

**Parameters**: 

  * **color** format as 0xAARRGGBB 


### function setTitleBGColor

```java
public void setTitleBGColor(
    int color
)
```

Changes the color of the reader's toolbar. 

**Parameters**: 

  * **color** format as 0xAARRGGBB 


### function setImmersive

```java
public void setImmersive(
    boolean immersive
)
```

show/hide toolbar and thumbnails slider 

**Parameters**: 

  * **immersive** if true the toolbar and thumbnail will be hidden (if visible), if false and hidden they will be shown 


### function getJsonFormFields

```java
public String getJsonFormFields()
```

Returns a json object that contains all the document form fields dictionary. 

**Return**: json object of all the document form fields dictionary (if-any), or ERROR otherwise 

### function getJsonFormFieldsAtPage

```java
public String getJsonFormFieldsAtPage(
    int pageno
)
```

Returns a json object that contains a specific page's form fields dictionary. 

**Parameters**: 

  * **pageno** the page number, 0-index (from 0 to [Document.GetPageCount](com.radaee.pdf.Document#function-getpagecount) - 1) 


**Return**: json object of the page's form fields dictionary (if-any), or ERROR otherwise 

### function setFormFieldsWithJSON

```java
public String setFormFieldsWithJSON(
    String json
)
```

Using the passed json, you can set the value of form fields like: Text fields, checkbox, combo, radio buttons. 

**Parameters**: 

  * **json** object of the document form fields dictionary 


### function getPageCount

```java
public int getPageCount()
```

Returns document's pages count. 

**Return**: document's pages count, -1 in case of error 

### function extractTextFromPage

```java
public String extractTextFromPage(
    int page
)
```

extract the text content of the given page 

**Parameters**: 

  * **page** the page number, 0-index (from 0 to [Document.GetPageCount](com.radaee.pdf.Document#function-getpagecount) - 1) 


**Return**: the given page's text 

### function encryptDocAs

```java
public String encryptDocAs(
    String dst,
    String upswd,
    String opswd,
    int perm,
    int method,
    String id
)
```

encrypt document and save into another file. 

**Parameters**: 

  * **dst** path to save， same as path parameter of SaveAs. 
  * **upswd** user password, can be null (is the public password (shared with authorized users). It's sufficient to open the file with applied permission mask set). 
  * **opswd** owner password, can be null (is the password that allow opening the file without any restriction from the permission mask). 
  * **perm** permission to set, same as GetPermission() method.

 bit 1-2 reserved

 bit 3(0x4) print

 bit 4(0x8) modify

 bit 5(0x10) extract text or image

 others: see PDF reference 
  * **method** set 3 means using AES 256bits encrypt(Acrobat X), V=5 and R = 6 mode, others AES with V=4 and R=4 mode. 
  * **id** must be 32 bytes for file ID. it is divided to 2 array in native library, as each 16 bytes (something like the encryption seed or salt in some other encryption scheme. That id is a reserved code that make password stronger). 


**Return**: Success of error. 



 this method require premium license. 


### function addToBookmarks

```java
public String addToBookmarks(
    Context mContext,
    String filePath,
    int page,
    String bookmarkLabel
)
```

Adds the given page to the bookmarks. 

**Parameters**: 

  * **mContext** context object 
  * **filePath** the original pdf file 
  * **page** 0 based page no. 
  * **bookmarkLabel** label of Bookmark (can be empty string) 


**Return**: a string that indicates the result 

### function removeBookmark

```java
public boolean removeBookmark(
    int page,
    String filePath
)
```

Removes the given page from bookmarks. 

**Parameters**: 

  * **page** 0 based page no. 
  * **filePath** the orignal pdf file 


**Return**: true or false. 

### function getBookmarksAsJson

```java
public String getBookmarksAsJson(
    String filePath
)
```

returns a list of bookmarked pages in json format 

**Parameters**: 

  * **filePath** the orignal pdf file 


**Return**: json string or null ex: [{"Page": 4,"Label": "Page: 5"}, {"Page": 1,"Label": "Page: 2"}] 

### function addAnnotAttachment

```java
public boolean addAnnotAttachment(
    String attachmentPath
)
```

add a file as an attachment. 

**Parameters**: 

  * **attachmentPath** absolute path name to the file. 


**Return**: true or false.



 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license. 


### function getTextAnnotationDetails

```java
public String getTextAnnotationDetails(
    int page
)
```


### function getMarkupAnnotationDetails

```java
public String getMarkupAnnotationDetails(
    int page
)
```


### function getCharIndex

```java
public int getCharIndex(
    int page,
    float x,
    float y
)
```


### function addTextAnnotation

```java
public void addTextAnnotation(
    int page,
    float x,
    float y,
    String text,
    String subject
)
```


### function addMarkupAnnotation

```java
public void addMarkupAnnotation(
    int page,
    int type,
    int index1,
    int index2
)
```


### function getPDFCoordinates

```java
public String getPDFCoordinates(
    int x,
    int y
)
```


### function getScreenCoordinates

```java
public String getScreenCoordinates(
    int pageno,
    float x,
    float y
)
```


### function getPDFRect

```java
public String getPDFRect(
    int left,
    int top,
    int right,
    int bottom
)
```


### function getScreenRect

```java
public String getScreenRect(
    int pageno,
    float left,
    float top,
    float right,
    float bottom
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

Render annot to a bitmap, and save it to the given path. 

**Parameters**: 

  * **page** the page number, 0-index (from 0 to [Document.GetPageCount](com.radaee.pdf.Document#function-getpagecount) - 1) 
  * **annotIndex** annotation index 
  * **renderPath** the directory path in which the annotation will be saved (ex:/mnt/sdcard/bitmap.png) (in case of sdcard make sure the WRITE_EXTERNAL_STORAGE permission is granted) 
  * **bitmapWidth** the desired width of the result bitmap, 0 in case of using original width 
  * **bitmapHeight** the desired height of the result bitmap, 0 in case of using original height 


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


### function saveDocumentToPath

```java
public boolean saveDocumentToPath(
    String path
)
```


### function closeReader

```java
public void closeReader()
```


### function willShowReader

```java
public void willShowReader()
```


**Reimplements**: [com.radaee.util.RadaeePluginCallback.PDFReaderListener.willShowReader](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-willshowreader)


### function didShowReader

```java
public void didShowReader()
```


**Reimplements**: [com.radaee.util.RadaeePluginCallback.PDFReaderListener.didShowReader](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-didshowreader)


### function willCloseReader

```java
public void willCloseReader()
```


**Reimplements**: [com.radaee.util.RadaeePluginCallback.PDFReaderListener.willCloseReader](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-willclosereader)


### function didCloseReader

```java
public void didCloseReader()
```


**Reimplements**: [com.radaee.util.RadaeePluginCallback.PDFReaderListener.didCloseReader](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-didclosereader)


### function didChangePage

```java
public void didChangePage(
    int pageno
)
```


**Reimplements**: [com.radaee.util.RadaeePluginCallback.PDFReaderListener.didChangePage](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-didchangepage)


### function didSearchTerm

```java
public void didSearchTerm(
    String query,
    boolean found
)
```


**Reimplements**: [com.radaee.util.RadaeePluginCallback.PDFReaderListener.didSearchTerm](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-didsearchterm)


### function onBlankTapped

```java
public void onBlankTapped(
    int pageno
)
```


**Reimplements**: [com.radaee.util.RadaeePluginCallback.PDFReaderListener.onBlankTapped](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-onblanktapped)


### function onAnnotTapped

```java
public void onAnnotTapped(
    Page.Annotation annot
)
```


**Reimplements**: [com.radaee.util.RadaeePluginCallback.PDFReaderListener.onAnnotTapped](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-onannottapped)


### function onDoubleTapped

```java
public void onDoubleTapped(
    int pageno,
    float x,
    float y
)
```


**Reimplements**: [com.radaee.util.RadaeePluginCallback.PDFReaderListener.onDoubleTapped](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-ondoubletapped)


### function onLongPressed

```java
public void onLongPressed(
    int pageno,
    float x,
    float y
)
```


**Reimplements**: [com.radaee.util.RadaeePluginCallback.PDFReaderListener.onLongPressed](com.radaee.util.RadaeePluginCallback.PDFReaderListener#function-onlongpressed)


## Public Attributes Documentation

### variable GPU_BASED_LAYOUT

```java
static final int GPU_BASED_LAYOUT = 0;
```


### variable CPU_BASED_LAYOUT

```java
static final int CPU_BASED_LAYOUT = 1;
```


### variable sHideSaveButton

```java
static boolean sHideSaveButton = false;
```


### variable sHideMoreButton

```java
static boolean sHideMoreButton = false;
```


### variable sHideUndoButton

```java
static boolean sHideUndoButton = false;
```


### variable sHideRedoButton

```java
static boolean sHideRedoButton = false;
```


### variable sHideShareButton

```java
static boolean sHideShareButton = false;
```


### variable sHidePrintButton

```java
static boolean sHidePrintButton = false;
```


### variable sHideAnnotButton

```java
static boolean sHideAnnotButton = false;
```


### variable sHideSelectButton

```java
static boolean sHideSelectButton = false;
```


### variable sHideSearchButton

```java
static boolean sHideSearchButton = false;
```


### variable sHideOutlineButton

```java
static boolean sHideOutlineButton = false;
```


### variable sHideViewModeButton

```java
static boolean sHideViewModeButton = false;
```


### variable sHideAddBookmarkButton

```java
static boolean sHideAddBookmarkButton = false;
```


### variable sHideShowBookmarksButton

```java
static boolean sHideShowBookmarksButton = false;
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
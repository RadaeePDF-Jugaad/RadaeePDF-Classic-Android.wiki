---
title: com.radaee.reader.GLView

---

# com.radaee.reader.GLView





Inherits from GLSurfaceView, [com.radaee.reader.GLCanvas.CanvasListener](com.radaee.reader.GLCanvas.CanvasListener)

## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[IAnnotOP](com.radaee.reader.GLView.IAnnotOP)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GLView](com.radaee.reader.GLView#function-glview)**(Context context) |
| | **[GLView](com.radaee.reader.GLView#function-glview)**(Context context, AttributeSet attrs) |
| void | **[surfaceCreated](com.radaee.reader.GLView#function-surfacecreated)**(SurfaceHolder holder)<br>fired when resume.  |
| void | **[surfaceDestroyed](com.radaee.reader.GLView#function-surfacedestroyed)**(SurfaceHolder holder) |
| void | **[PDFCloseOnUI](com.radaee.reader.GLView#function-pdfcloseonui)**() |
| void | **[PDFClose](com.radaee.reader.GLView#function-pdfclose)**() |
| void | **[setAnnotMenu](com.radaee.reader.GLView#function-setannotmenu)**([UIAnnotMenu](com.radaee.annotui.UIAnnotMenu) aMenu) |
| void | **[PDFOpen](com.radaee.reader.GLView#function-pdfopen)**([Document](com.radaee.pdf.Document) doc, [ILayoutView.PDFLayoutListener](com.radaee.view.ILayoutView.PDFLayoutListener) listener, [GLCanvas](com.radaee.reader.GLCanvas) canvas, int page_gap) |
| void | **[PDFSaveView](com.radaee.reader.GLView#function-pdfsaveview)**() |
| void | **[PDFRestoreView](com.radaee.reader.GLView#function-pdfrestoreview)**() |
| int | **[PDFGetView](com.radaee.reader.GLView#function-pdfgetview)**() |
| void | **[PDFSetView](com.radaee.reader.GLView#function-pdfsetview)**(int view_mode) |
| boolean | **[onTouchEvent](com.radaee.reader.GLView#function-ontouchevent)**(MotionEvent event) |
| void | **[drawLayer](com.radaee.reader.GLView#function-drawlayer)**(Canvas canvas) |
| void | **[PDFSetInk](com.radaee.reader.GLView#function-pdfsetink)**(int code) |
| void | **[PDFSetPolygon](com.radaee.reader.GLView#function-pdfsetpolygon)**(int code) |
| void | **[PDFSetPolyline](com.radaee.reader.GLView#function-pdfsetpolyline)**(int code) |
| void | **[PDFSetRect](com.radaee.reader.GLView#function-pdfsetrect)**(int code) |
| void | **[PDFSetEllipse](com.radaee.reader.GLView#function-pdfsetellipse)**(int code) |
| void | **[PDFSetSelect](com.radaee.reader.GLView#function-pdfsetselect)**() |
| void | **[PDFSetNote](com.radaee.reader.GLView#function-pdfsetnote)**(int code) |
| void | **[PDFSetLine](com.radaee.reader.GLView#function-pdfsetline)**(int code) |
| void | **[PDFSetStamp](com.radaee.reader.GLView#function-pdfsetstamp)**(int code) |
| void | **[PDFSetEditbox](com.radaee.reader.GLView#function-pdfseteditbox)**(int code) |
| void | **[PDFCancelAnnot](com.radaee.reader.GLView#function-pdfcancelannot)**() |
| void | **[PDFRemoveAnnot](com.radaee.reader.GLView#function-pdfremoveannot)**() |
| void | **[PDFEndAnnot](com.radaee.reader.GLView#function-pdfendannot)**() |
| void | **[onEditPopup](com.radaee.reader.GLView#function-oneditpopup)**() |
| void | **[PDFPerformAnnot](com.radaee.reader.GLView#function-pdfperformannot)**() |
| final void | **[PDFFindStart](com.radaee.reader.GLView#function-pdffindstart)**(String key, boolean match_case, boolean whole_word) |
| final void | **[PDFFind](com.radaee.reader.GLView#function-pdffind)**(int dir) |
| final void | **[PDFFindEnd](com.radaee.reader.GLView#function-pdffindend)**() |
| boolean | **[PDFSetSelMarkup](com.radaee.reader.GLView#function-pdfsetselmarkup)**(int type) |
| [Document](com.radaee.pdf.Document) | **[PDFGetDoc](com.radaee.reader.GLView#function-pdfgetdoc)**() |
| void | **[BundleSavePos](com.radaee.reader.GLView#function-bundlesavepos)**(Bundle bundle) |
| void | **[BundleRestorePos](com.radaee.reader.GLView#function-bundlerestorepos)**(Bundle bundle) |
| void | **[PDFGotoPage](com.radaee.reader.GLView#function-pdfgotopage)**(int pageno) |
| void | **[PDFGotoDest](com.radaee.reader.GLView#function-pdfgotodest)**(int[] vals) |
| void | **[PDFScrolltoPage](com.radaee.reader.GLView#function-pdfscrolltopage)**(int pageno) |
| void | **[PDFUndo](com.radaee.reader.GLView#function-pdfundo)**() |
| void | **[PDFRedo](com.radaee.reader.GLView#function-pdfredo)**() |
| void | **[setReadOnly](com.radaee.reader.GLView#function-setreadonly)**(boolean readonly) |
| boolean | **[PDFCanSave](com.radaee.reader.GLView#function-pdfcansave)**() |
| boolean | **[PDFSave](com.radaee.reader.GLView#function-pdfsave)**() |
| void | **[PDFSetBGColor](com.radaee.reader.GLView#function-pdfsetbgcolor)**(int color) |
| void | **[PDFUpdatePage](com.radaee.reader.GLView#function-pdfupdatepage)**(int pageno) |
| int | **[PDFGetCurrPage](com.radaee.reader.GLView#function-pdfgetcurrpage)**() |
| float[] | **[toPDFRect](com.radaee.reader.GLView#function-topdfrect)**(float[] viewRect) |
| final [GLLayout.PDFPos](com.radaee.view.GLLayout.PDFPos) | **[PDFGetPos](com.radaee.reader.GLView#function-pdfgetpos)**(int x, int y) |
| void | **[PDFSetScale](com.radaee.reader.GLView#function-pdfsetscale)**(final float scale) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| final int | **[STA_NONE](com.radaee.reader.GLView#variable-sta-none)**  |
| final int | **[STA_ZOOM](com.radaee.reader.GLView#variable-sta-zoom)**  |
| final int | **[STA_SELECT](com.radaee.reader.GLView#variable-sta-select)**  |
| final int | **[STA_INK](com.radaee.reader.GLView#variable-sta-ink)**  |
| final int | **[STA_RECT](com.radaee.reader.GLView#variable-sta-rect)**  |
| final int | **[STA_ELLIPSE](com.radaee.reader.GLView#variable-sta-ellipse)**  |
| final int | **[STA_NOTE](com.radaee.reader.GLView#variable-sta-note)**  |
| final int | **[STA_LINE](com.radaee.reader.GLView#variable-sta-line)**  |
| final int | **[STA_STAMP](com.radaee.reader.GLView#variable-sta-stamp)**  |
| final int | **[STA_EDITBOX](com.radaee.reader.GLView#variable-sta-editbox)**  |
| final int | **[STA_POLYGON](com.radaee.reader.GLView#variable-sta-polygon)**  |
| final int | **[STA_POLYLINE](com.radaee.reader.GLView#variable-sta-polyline)**  |
| final int | **[STA_ANNOT](com.radaee.reader.GLView#variable-sta-annot)**  |

## Public Functions Documentation

### function GLView

```java
public GLView(
    Context context
)
```


### function GLView

```java
public GLView(
    Context context,
    AttributeSet attrs
)
```


### function surfaceCreated

```java
public void surfaceCreated(
    SurfaceHolder holder
)
```

fired when resume. 

**Parameters**: 

  * **holder** SurfaceHolder object 


### function surfaceDestroyed

```java
public void surfaceDestroyed(
    SurfaceHolder holder
)
```


### function PDFCloseOnUI

```java
public void PDFCloseOnUI()
```


### function PDFClose

```java
public void PDFClose()
```


### function setAnnotMenu

```java
public void setAnnotMenu(
    UIAnnotMenu aMenu
)
```


### function PDFOpen

```java
public void PDFOpen(
    Document doc,
    ILayoutView.PDFLayoutListener listener,
    GLCanvas canvas,
    int page_gap
)
```


### function PDFSaveView

```java
public void PDFSaveView()
```


### function PDFRestoreView

```java
public void PDFRestoreView()
```


### function PDFGetView

```java
public int PDFGetView()
```


### function PDFSetView

```java
public void PDFSetView(
    int view_mode
)
```


### function onTouchEvent

```java
public boolean onTouchEvent(
    MotionEvent event
)
```


### function drawLayer

```java
public void drawLayer(
    Canvas canvas
)
```


**Reimplements**: [com.radaee.reader.GLCanvas.CanvasListener.drawLayer](com.radaee.reader.GLCanvas.CanvasListener#function-drawlayer)


### function PDFSetInk

```java
public void PDFSetInk(
    int code
)
```


### function PDFSetPolygon

```java
public void PDFSetPolygon(
    int code
)
```


### function PDFSetPolyline

```java
public void PDFSetPolyline(
    int code
)
```


### function PDFSetRect

```java
public void PDFSetRect(
    int code
)
```


### function PDFSetEllipse

```java
public void PDFSetEllipse(
    int code
)
```


### function PDFSetSelect

```java
public void PDFSetSelect()
```


### function PDFSetNote

```java
public void PDFSetNote(
    int code
)
```


### function PDFSetLine

```java
public void PDFSetLine(
    int code
)
```


### function PDFSetStamp

```java
public void PDFSetStamp(
    int code
)
```


### function PDFSetEditbox

```java
public void PDFSetEditbox(
    int code
)
```


### function PDFCancelAnnot

```java
public void PDFCancelAnnot()
```


### function PDFRemoveAnnot

```java
public void PDFRemoveAnnot()
```


### function PDFEndAnnot

```java
public void PDFEndAnnot()
```


### function onEditPopup

```java
public void onEditPopup()
```


### function PDFPerformAnnot

```java
public void PDFPerformAnnot()
```


### function PDFFindStart

```java
public final void PDFFindStart(
    String key,
    boolean match_case,
    boolean whole_word
)
```


### function PDFFind

```java
public final void PDFFind(
    int dir
)
```


### function PDFFindEnd

```java
public final void PDFFindEnd()
```


### function PDFSetSelMarkup

```java
public boolean PDFSetSelMarkup(
    int type
)
```


### function PDFGetDoc

```java
public Document PDFGetDoc()
```


### function BundleSavePos

```java
public void BundleSavePos(
    Bundle bundle
)
```


### function BundleRestorePos

```java
public void BundleRestorePos(
    Bundle bundle
)
```


### function PDFGotoPage

```java
public void PDFGotoPage(
    int pageno
)
```


### function PDFGotoDest

```java
public void PDFGotoDest(
    int[] vals
)
```


### function PDFScrolltoPage

```java
public void PDFScrolltoPage(
    int pageno
)
```


### function PDFUndo

```java
public void PDFUndo()
```


### function PDFRedo

```java
public void PDFRedo()
```


### function setReadOnly

```java
public void setReadOnly(
    boolean readonly
)
```


### function PDFCanSave

```java
public boolean PDFCanSave()
```


### function PDFSave

```java
public boolean PDFSave()
```


### function PDFSetBGColor

```java
public void PDFSetBGColor(
    int color
)
```


### function PDFUpdatePage

```java
public void PDFUpdatePage(
    int pageno
)
```


### function PDFGetCurrPage

```java
public int PDFGetCurrPage()
```


### function toPDFRect

```java
public float[] toPDFRect(
    float[] viewRect
)
```


### function PDFGetPos

```java
public final GLLayout.PDFPos PDFGetPos(
    int x,
    int y
)
```


### function PDFSetScale

```java
public void PDFSetScale(
    final float scale
)
```


## Protected Attributes Documentation

### variable STA_NONE

```java
static final int STA_NONE = 0;
```


### variable STA_ZOOM

```java
static final int STA_ZOOM = 1;
```


### variable STA_SELECT

```java
static final int STA_SELECT = 2;
```


### variable STA_INK

```java
static final int STA_INK = 3;
```


### variable STA_RECT

```java
static final int STA_RECT = 4;
```


### variable STA_ELLIPSE

```java
static final int STA_ELLIPSE = 5;
```


### variable STA_NOTE

```java
static final int STA_NOTE = 6;
```


### variable STA_LINE

```java
static final int STA_LINE = 7;
```


### variable STA_STAMP

```java
static final int STA_STAMP = 8;
```


### variable STA_EDITBOX

```java
static final int STA_EDITBOX = 9;
```


### variable STA_POLYGON

```java
static final int STA_POLYGON = 10;
```


### variable STA_POLYLINE

```java
static final int STA_POLYLINE = 11;
```


### variable STA_ANNOT

```java
static final int STA_ANNOT = 100;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
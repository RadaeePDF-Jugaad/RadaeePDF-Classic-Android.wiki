---
title: com.radaee.reader.PDFLayoutView

---

# com.radaee.reader.PDFLayoutView





Inherits from View, [com.radaee.view.ILayoutView](com.radaee.view.ILayoutView), [com.radaee.view.PDFLayout.LayoutListener](com.radaee.view.PDFLayout.LayoutListener)

## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[IAnnotOP](com.radaee.reader.PDFLayoutView.IAnnotOP)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFLayoutView](com.radaee.reader.PDFLayoutView#function-pdflayoutview)**(Context context) |
| | **[PDFLayoutView](com.radaee.reader.PDFLayoutView#function-pdflayoutview)**(Context context, AttributeSet attrs) |
| boolean | **[onTouchEvent](com.radaee.reader.PDFLayoutView#function-ontouchevent)**(MotionEvent event) |
| void | **[computeScroll](com.radaee.reader.PDFLayoutView#function-computescroll)**() |
| int | **[PDFGetView](com.radaee.reader.PDFLayoutView#function-pdfgetview)**() |
| void | **[PDFSetView](com.radaee.reader.PDFLayoutView#function-pdfsetview)**(int vmode)<br>set view mode, it sam as Global.def_mode.  |
| void | **[PDFSaveView](com.radaee.reader.PDFLayoutView#function-pdfsaveview)**() |
| void | **[PDFRestoreView](com.radaee.reader.PDFLayoutView#function-pdfrestoreview)**() |
| void | **[PDFOpen](com.radaee.reader.PDFLayoutView#function-pdfopen)**([Document](com.radaee.pdf.Document) doc, [ILayoutView.PDFLayoutListener](com.radaee.view.ILayoutView.PDFLayoutListener) listener) |
| void | **[setAnnotMenu](com.radaee.reader.PDFLayoutView#function-setannotmenu)**([UIAnnotMenu](com.radaee.annotui.UIAnnotMenu) amenu) |
| void | **[PDFSetBmpFormat](com.radaee.reader.PDFLayoutView#function-pdfsetbmpformat)**(Bitmap.Config format) |
| void | **[PDFGotoPage](com.radaee.reader.PDFLayoutView#function-pdfgotopage)**(int pageno) |
| void | **[PDFGotoDest](com.radaee.reader.PDFLayoutView#function-pdfgotodest)**(int[] vals) |
| void | **[PDFScrolltoPage](com.radaee.reader.PDFLayoutView#function-pdfscrolltopage)**(int pageno) |
| void | **[PDFCloseOnUI](com.radaee.reader.PDFLayoutView#function-pdfcloseonui)**() |
| void | **[PDFClose](com.radaee.reader.PDFLayoutView#function-pdfclose)**()<br>close reader.  |
| boolean | **[PDFIsOpen](com.radaee.reader.PDFLayoutView#function-pdfisopen)**() |
| void | **[OnPageChanged](com.radaee.reader.PDFLayoutView#function-onpagechanged)**(int pageno)<br>fired when pageno changed.  |
| void | **[OnPageRendered](com.radaee.reader.PDFLayoutView#function-onpagerendered)**(int pageno) |
| void | **[OnCacheRendered](com.radaee.reader.PDFLayoutView#function-oncacherendered)**(int pageno) |
| void | **[OnFound](com.radaee.reader.PDFLayoutView#function-onfound)**(boolean found)<br>fired when searching end.  |
| void | **[OnPageDisplayed](com.radaee.reader.PDFLayoutView#function-onpagedisplayed)**(Canvas canvas, [VPage](com.radaee.view.VPage) vpage)<br>fired when a page displayed.  |
| void | **[OnTimer](com.radaee.reader.PDFLayoutView#function-ontimer)**() |
| boolean | **[PDFSetAttachment](com.radaee.reader.PDFLayoutView#function-pdfsetattachment)**(String attachmentPath) |
| void | **[PDFSetInk](com.radaee.reader.PDFLayoutView#function-pdfsetink)**(int code)<br>set [Ink](com.radaee.pdf.Ink) status.  |
| void | **[PDFSetPolygon](com.radaee.reader.PDFLayoutView#function-pdfsetpolygon)**(int code) |
| void | **[PDFSetPolyline](com.radaee.reader.PDFLayoutView#function-pdfsetpolyline)**(int code) |
| void | **[PDFSetRect](com.radaee.reader.PDFLayoutView#function-pdfsetrect)**(int code)<br>set Rect status.  |
| void | **[PDFSetEllipse](com.radaee.reader.PDFLayoutView#function-pdfsetellipse)**(int code)<br>set Ellipse status.  |
| void | **[PDFSetSelect](com.radaee.reader.PDFLayoutView#function-pdfsetselect)**()<br>set select status or end status.  |
| void | **[PDFSetNote](com.radaee.reader.PDFLayoutView#function-pdfsetnote)**(int code)<br>set Note status.  |
| void | **[PDFSetLine](com.radaee.reader.PDFLayoutView#function-pdfsetline)**(int code)<br>set Line status.  |
| void | **[PDFSetStamp](com.radaee.reader.PDFLayoutView#function-pdfsetstamp)**(int code)<br>set Stamp status.  |
| void | **[PDFSetEditbox](com.radaee.reader.PDFLayoutView#function-pdfseteditbox)**(int code)<br>set editbox status.  |
| void | **[PDFCancelAnnot](com.radaee.reader.PDFLayoutView#function-pdfcancelannot)**() |
| void | **[PDFRemoveAnnot](com.radaee.reader.PDFLayoutView#function-pdfremoveannot)**() |
| void | **[PDFEndAnnot](com.radaee.reader.PDFLayoutView#function-pdfendannot)**() |
| void | **[onEditPopup](com.radaee.reader.PDFLayoutView#function-oneditpopup)**() |
| void | **[PDFPerformAnnot](com.radaee.reader.PDFLayoutView#function-pdfperformannot)**() |
| final void | **[PDFFindStart](com.radaee.reader.PDFLayoutView#function-pdffindstart)**(String key, boolean match_case, boolean whole_word) |
| final void | **[PDFFindStart](com.radaee.reader.PDFLayoutView#function-pdffindstart)**(String key, boolean match_case, boolean whole_word, boolean skipBlank) |
| final void | **[PDFFind](com.radaee.reader.PDFLayoutView#function-pdffind)**(int dir) |
| final void | **[PDFFindEnd](com.radaee.reader.PDFLayoutView#function-pdffindend)**() |
| boolean | **[PDFSetSelMarkup](com.radaee.reader.PDFLayoutView#function-pdfsetselmarkup)**(int type) |
| final [PDFPos](com.radaee.view.PDFLayout.PDFPos) | **[PDFGetPos](com.radaee.reader.PDFLayoutView#function-pdfgetpos)**(int x, int y) |
| final void | **[PDFSetPos](com.radaee.reader.PDFLayoutView#function-pdfsetpos)**([PDFPos](com.radaee.view.PDFLayout.PDFPos) pos, int x, int y) |
| void | **[BundleSavePos](com.radaee.reader.PDFLayoutView#function-bundlesavepos)**(Bundle bundle) |
| void | **[BundleRestorePos](com.radaee.reader.PDFLayoutView#function-bundlerestorepos)**(Bundle bundle) |
| final [Document](com.radaee.pdf.Document) | **[PDFGetDoc](com.radaee.reader.PDFLayoutView#function-pdfgetdoc)**() |
| final boolean | **[PDFCanSave](com.radaee.reader.PDFLayoutView#function-pdfcansave)**() |
| boolean | **[PDFSave](com.radaee.reader.PDFLayoutView#function-pdfsave)**() |
| void | **[PDFUndo](com.radaee.reader.PDFLayoutView#function-pdfundo)**() |
| void | **[PDFRedo](com.radaee.reader.PDFLayoutView#function-pdfredo)**() |
| float | **[PDFGetScale](com.radaee.reader.PDFLayoutView#function-pdfgetscale)**() |
| float | **[PDFGetMinScale](com.radaee.reader.PDFLayoutView#function-pdfgetminscale)**() |
| float | **[PDFGetX](com.radaee.reader.PDFLayoutView#function-pdfgetx)**() |
| float | **[PDFGetY](com.radaee.reader.PDFLayoutView#function-pdfgety)**() |
| void | **[PDFUpdatePage](com.radaee.reader.PDFLayoutView#function-pdfupdatepage)**(int pageno) |
| void | **[setReadOnly](com.radaee.reader.PDFLayoutView#function-setreadonly)**(boolean readonly) |
| void | **[PDFSetZoom](com.radaee.reader.PDFLayoutView#function-pdfsetzoom)**(int vx, int vy, [PDFPos](com.radaee.view.PDFLayout.PDFPos) pos, float zoom) |
| float | **[PDFGetZoom](com.radaee.reader.PDFLayoutView#function-pdfgetzoom)**() |
| float[] | **[toPDFRect](com.radaee.reader.PDFLayoutView#function-topdfrect)**(float[] viewRect) |
| int | **[GetScreenX](com.radaee.reader.PDFLayoutView#function-getscreenx)**(float pdfX, int pageno) |
| int | **[GetScreenY](com.radaee.reader.PDFLayoutView#function-getscreeny)**(float pdfY, int pageno) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[onSizeChanged](com.radaee.reader.PDFLayoutView#function-onsizechanged)**(int w, int h, int oldw, int oldh) |
| void | **[onDraw](com.radaee.reader.PDFLayoutView#function-ondraw)**(Canvas canvas)<br>the draw function invoke onDraw and then call dispatchDraw.  |
| void | **[finalize](com.radaee.reader.PDFLayoutView#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| final int | **[STA_NONE](com.radaee.reader.PDFLayoutView#variable-sta-none)**  |
| final int | **[STA_ZOOM](com.radaee.reader.PDFLayoutView#variable-sta-zoom)**  |
| final int | **[STA_SELECT](com.radaee.reader.PDFLayoutView#variable-sta-select)**  |
| final int | **[STA_INK](com.radaee.reader.PDFLayoutView#variable-sta-ink)**  |
| final int | **[STA_RECT](com.radaee.reader.PDFLayoutView#variable-sta-rect)**  |
| final int | **[STA_ELLIPSE](com.radaee.reader.PDFLayoutView#variable-sta-ellipse)**  |
| final int | **[STA_NOTE](com.radaee.reader.PDFLayoutView#variable-sta-note)**  |
| final int | **[STA_LINE](com.radaee.reader.PDFLayoutView#variable-sta-line)**  |
| final int | **[STA_STAMP](com.radaee.reader.PDFLayoutView#variable-sta-stamp)**  |
| final int | **[STA_EDITBOX](com.radaee.reader.PDFLayoutView#variable-sta-editbox)**  |
| final int | **[STA_POLYGON](com.radaee.reader.PDFLayoutView#variable-sta-polygon)**  |
| final int | **[STA_POLYLINE](com.radaee.reader.PDFLayoutView#variable-sta-polyline)**  |
| final int | **[STA_ANNOT](com.radaee.reader.PDFLayoutView#variable-sta-annot)**  |
| Bitmap.Config | **[m_bmp_format](com.radaee.reader.PDFLayoutView#variable-m-bmp-format)**  |
| [PDFLayout](com.radaee.view.PDFLayout) | **[m_layout](com.radaee.reader.PDFLayoutView#variable-m-layout)**  |
| int | **[m_status](com.radaee.reader.PDFLayoutView#variable-m-status)**  |
| [PDFPos](com.radaee.view.PDFLayout.PDFPos) | **[m_goto_pos](com.radaee.reader.PDFLayoutView#variable-m-goto-pos)**  |
| GestureDetector | **[m_gesture](com.radaee.reader.PDFLayoutView#variable-m-gesture)**  |

## Additional inherited members

**Public Classes inherited from [com.radaee.view.ILayoutView](com.radaee.view.ILayoutView)**

|                | Name           |
| -------------- | -------------- |
| interface | **[PDFLayoutListener](com.radaee.view.ILayoutView.PDFLayoutListener)**  |
| interface | **[IVPage](com.radaee.view.ILayoutView.IVPage)**  |


## Public Functions Documentation

### function PDFLayoutView

```java
public PDFLayoutView(
    Context context
)
```


### function PDFLayoutView

```java
public PDFLayoutView(
    Context context,
    AttributeSet attrs
)
```


### function onTouchEvent

```java
public boolean onTouchEvent(
    MotionEvent event
)
```


### function computeScroll

```java
public void computeScroll()
```


### function PDFGetView

```java
public int PDFGetView()
```


### function PDFSetView

```java
public void PDFSetView(
    int vmode
)
```

set view mode, it sam as Global.def_mode. 

**Parameters**: 

  * **vmode** view mode 0:vertical

 1:horizon

 2:curl effect(opengl only)

 3:single

 4:SingleEx

 5:Reflow(opengl only)

 6:show 2 page as 1 page in land scape mode 


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetView](com.radaee.view.ILayoutView#function-pdfsetview)


### function PDFSaveView

```java
public void PDFSaveView()
```


### function PDFRestoreView

```java
public void PDFRestoreView()
```


### function PDFOpen

```java
public void PDFOpen(
    Document doc,
    ILayoutView.PDFLayoutListener listener
)
```


### function setAnnotMenu

```java
public void setAnnotMenu(
    UIAnnotMenu amenu
)
```


### function PDFSetBmpFormat

```java
public void PDFSetBmpFormat(
    Bitmap.Config format
)
```


### function PDFGotoPage

```java
public void PDFGotoPage(
    int pageno
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFGotoPage](com.radaee.view.ILayoutView#function-pdfgotopage)


### function PDFGotoDest

```java
public void PDFGotoDest(
    int[] vals
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFGotoDest](com.radaee.view.ILayoutView#function-pdfgotodest)


### function PDFScrolltoPage

```java
public void PDFScrolltoPage(
    int pageno
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFScrolltoPage](com.radaee.view.ILayoutView#function-pdfscrolltopage)


### function PDFCloseOnUI

```java
public void PDFCloseOnUI()
```


### function PDFClose

```java
public void PDFClose()
```

close reader. 

**Reimplements**: [com.radaee.view.ILayoutView.PDFClose](com.radaee.view.ILayoutView#function-pdfclose)


### function PDFIsOpen

```java
public boolean PDFIsOpen()
```


### function OnPageChanged

```java
public void OnPageChanged(
    int pageno
)
```

fired when pageno changed. 

**Parameters**: 

  * **pageno** pageno.


**Reimplements**: [com.radaee.view.PDFLayout.LayoutListener.OnPageChanged](com.radaee.view.PDFLayout.LayoutListener#function-onpagechanged)


### function OnPageRendered

```java
public void OnPageRendered(
    int pageno
)
```


**Reimplements**: [com.radaee.view.PDFLayout.LayoutListener.OnPageRendered](com.radaee.view.PDFLayout.LayoutListener#function-onpagerendered)


### function OnCacheRendered

```java
public void OnCacheRendered(
    int pageno
)
```


**Reimplements**: [com.radaee.view.PDFLayout.LayoutListener.OnCacheRendered](com.radaee.view.PDFLayout.LayoutListener#function-oncacherendered)


### function OnFound

```java
public void OnFound(
    boolean found
)
```

fired when searching end. 

**Parameters**: 

  * **found** true if found, otherwise pass false. 


**Reimplements**: [com.radaee.view.PDFLayout.LayoutListener.OnFound](com.radaee.view.PDFLayout.LayoutListener#function-onfound)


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


**Reimplements**: [com.radaee.view.PDFLayout.LayoutListener.OnPageDisplayed](com.radaee.view.PDFLayout.LayoutListener#function-onpagedisplayed)


### function OnTimer

```java
public void OnTimer()
```


**Reimplements**: [com.radaee.view.PDFLayout.LayoutListener.OnTimer](com.radaee.view.PDFLayout.LayoutListener#function-ontimer)


### function PDFSetAttachment

```java
public boolean PDFSetAttachment(
    String attachmentPath
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetAttachment](com.radaee.view.ILayoutView#function-pdfsetattachment)


### function PDFSetInk

```java
public void PDFSetInk(
    int code
)
```

set [Ink](com.radaee.pdf.Ink) status. 

**Parameters**: 

  * **code** 

 0: set to [Ink](com.radaee.pdf.Ink) status

 1: end and confirm [Ink](com.radaee.pdf.Ink) status

 2: cancel [Ink](com.radaee.pdf.Ink) status 


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetInk](com.radaee.view.ILayoutView#function-pdfsetink)


### function PDFSetPolygon

```java
public void PDFSetPolygon(
    int code
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetPolygon](com.radaee.view.ILayoutView#function-pdfsetpolygon)


### function PDFSetPolyline

```java
public void PDFSetPolyline(
    int code
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetPolyline](com.radaee.view.ILayoutView#function-pdfsetpolyline)


### function PDFSetRect

```java
public void PDFSetRect(
    int code
)
```

set Rect status. 

**Parameters**: 

  * **code** 

 0: set to Rect status

 1: end and confirm Rect status

 2: cancel Rect status 


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetRect](com.radaee.view.ILayoutView#function-pdfsetrect)


### function PDFSetEllipse

```java
public void PDFSetEllipse(
    int code
)
```

set Ellipse status. 

**Parameters**: 

  * **code** 

 0: set to Ellipse status

 1: end and confirm Ellipse status

 2: cancel Ellipse status 


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetEllipse](com.radaee.view.ILayoutView#function-pdfsetellipse)


### function PDFSetSelect

```java
public void PDFSetSelect()
```

set select status or end status. 

**Reimplements**: [com.radaee.view.ILayoutView.PDFSetSelect](com.radaee.view.ILayoutView#function-pdfsetselect)




 if current status is select status, set status to none.

 if current status is none status, set status to select. 


### function PDFSetNote

```java
public void PDFSetNote(
    int code
)
```

set Note status. 

**Parameters**: 

  * **code** 

 0: set to Note status

 1: end and confirm Note status

 2: cancel Note status 


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetNote](com.radaee.view.ILayoutView#function-pdfsetnote)


### function PDFSetLine

```java
public void PDFSetLine(
    int code
)
```

set Line status. 

**Parameters**: 

  * **code** 

 0: set to Line status

 1: end and confirm Line status

 2: cancel Line status 


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetLine](com.radaee.view.ILayoutView#function-pdfsetline)


### function PDFSetStamp

```java
public void PDFSetStamp(
    int code
)
```

set Stamp status. 

**Parameters**: 

  * **code** 

 0: set to Stamp status

 1: end and confirm Stamp status

 2: cancel Stamp status 


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetStamp](com.radaee.view.ILayoutView#function-pdfsetstamp)


### function PDFSetEditbox

```java
public void PDFSetEditbox(
    int code
)
```

set editbox status. 

**Parameters**: 

  * **code** 

 0: set to Editbox status

 1: end and confirm Editbox status

 2: cancel Editbox status 


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetEditbox](com.radaee.view.ILayoutView#function-pdfseteditbox)


### function PDFCancelAnnot

```java
public void PDFCancelAnnot()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFCancelAnnot](com.radaee.view.ILayoutView#function-pdfcancelannot)


### function PDFRemoveAnnot

```java
public void PDFRemoveAnnot()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFRemoveAnnot](com.radaee.view.ILayoutView#function-pdfremoveannot)


### function PDFEndAnnot

```java
public void PDFEndAnnot()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFEndAnnot](com.radaee.view.ILayoutView#function-pdfendannot)


### function onEditPopup

```java
public void onEditPopup()
```


### function PDFPerformAnnot

```java
public void PDFPerformAnnot()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFPerformAnnot](com.radaee.view.ILayoutView#function-pdfperformannot)


### function PDFFindStart

```java
public final void PDFFindStart(
    String key,
    boolean match_case,
    boolean whole_word
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFFindStart](com.radaee.view.ILayoutView#function-pdffindstart)


### function PDFFindStart

```java
public final void PDFFindStart(
    String key,
    boolean match_case,
    boolean whole_word,
    boolean skipBlank
)
```


### function PDFFind

```java
public final void PDFFind(
    int dir
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFFind](com.radaee.view.ILayoutView#function-pdffind)


### function PDFFindEnd

```java
public final void PDFFindEnd()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFFindEnd](com.radaee.view.ILayoutView#function-pdffindend)


### function PDFSetSelMarkup

```java
public boolean PDFSetSelMarkup(
    int type
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetSelMarkup](com.radaee.view.ILayoutView#function-pdfsetselmarkup)


### function PDFGetPos

```java
public final PDFPos PDFGetPos(
    int x,
    int y
)
```


### function PDFSetPos

```java
public final void PDFSetPos(
    PDFPos pos,
    int x,
    int y
)
```


### function BundleSavePos

```java
public void BundleSavePos(
    Bundle bundle
)
```


**Reimplements**: [com.radaee.view.ILayoutView.BundleSavePos](com.radaee.view.ILayoutView#function-bundlesavepos)


### function BundleRestorePos

```java
public void BundleRestorePos(
    Bundle bundle
)
```


**Reimplements**: [com.radaee.view.ILayoutView.BundleRestorePos](com.radaee.view.ILayoutView#function-bundlerestorepos)


### function PDFGetDoc

```java
public final Document PDFGetDoc()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFGetDoc](com.radaee.view.ILayoutView#function-pdfgetdoc)


### function PDFCanSave

```java
public final boolean PDFCanSave()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFCanSave](com.radaee.view.ILayoutView#function-pdfcansave)


### function PDFSave

```java
public boolean PDFSave()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFSave](com.radaee.view.ILayoutView#function-pdfsave)


### function PDFUndo

```java
public void PDFUndo()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFUndo](com.radaee.view.ILayoutView#function-pdfundo)


### function PDFRedo

```java
public void PDFRedo()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFRedo](com.radaee.view.ILayoutView#function-pdfredo)


### function PDFGetScale

```java
public float PDFGetScale()
```


### function PDFGetMinScale

```java
public float PDFGetMinScale()
```


### function PDFGetX

```java
public float PDFGetX()
```


### function PDFGetY

```java
public float PDFGetY()
```


### function PDFUpdatePage

```java
public void PDFUpdatePage(
    int pageno
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFUpdatePage](com.radaee.view.ILayoutView#function-pdfupdatepage)


### function setReadOnly

```java
public void setReadOnly(
    boolean readonly
)
```


### function PDFSetZoom

```java
public void PDFSetZoom(
    int vx,
    int vy,
    PDFPos pos,
    float zoom
)
```


### function PDFGetZoom

```java
public float PDFGetZoom()
```


### function toPDFRect

```java
public float[] toPDFRect(
    float[] viewRect
)
```


### function GetScreenX

```java
public int GetScreenX(
    float pdfX,
    int pageno
)
```


**Reimplements**: [com.radaee.view.ILayoutView.GetScreenX](com.radaee.view.ILayoutView#function-getscreenx)


### function GetScreenY

```java
public int GetScreenY(
    float pdfY,
    int pageno
)
```


**Reimplements**: [com.radaee.view.ILayoutView.GetScreenY](com.radaee.view.ILayoutView#function-getscreeny)


## Protected Functions Documentation

### function onSizeChanged

```java
protected void onSizeChanged(
    int w,
    int h,
    int oldw,
    int oldh
)
```


### function onDraw

```java
protected void onDraw(
    Canvas canvas
)
```

the draw function invoke onDraw and then call dispatchDraw. 

**Parameters**: 

  * **canvas** Canvas object 


so we override only to draw on Canvas to reduce drawing time. 


### function finalize

```java
protected void finalize()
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


### variable m_bmp_format

```java
Bitmap.Config m_bmp_format = Bitmap.Config.ALPHA_8;
```


### variable m_layout

```java
PDFLayout m_layout;
```


### variable m_status

```java
int m_status = STA_NONE;
```


### variable m_goto_pos

```java
PDFPos m_goto_pos = null;
```


### variable m_gesture

```java
GestureDetector m_gesture;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
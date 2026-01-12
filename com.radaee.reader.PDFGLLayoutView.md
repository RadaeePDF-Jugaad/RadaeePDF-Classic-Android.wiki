---
title: com.radaee.reader.PDFGLLayoutView

---

# com.radaee.reader.PDFGLLayoutView





Inherits from RelativeLayout, [com.radaee.view.ILayoutView](com.radaee.view.ILayoutView)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFGLLayoutView](com.radaee.reader.PDFGLLayoutView#function-pdfgllayoutview)**(Context context) |
| | **[PDFGLLayoutView](com.radaee.reader.PDFGLLayoutView#function-pdfgllayoutview)**(Context context, AttributeSet attrs) |
| void | **[PDFOpen](com.radaee.reader.PDFGLLayoutView#function-pdfopen)**([Document](com.radaee.pdf.Document) doc, [ILayoutView.PDFLayoutListener](com.radaee.view.ILayoutView.PDFLayoutListener) listener) |
| void | **[PDFSetView](com.radaee.reader.PDFGLLayoutView#function-pdfsetview)**(int vmode)<br>set view mode, it sam as Global.def_mode.  |
| int | **[PDFGetView](com.radaee.reader.PDFGLLayoutView#function-pdfgetview)**() |
| void | **[PDFCloseOnUI](com.radaee.reader.PDFGLLayoutView#function-pdfcloseonui)**() |
| void | **[PDFClose](com.radaee.reader.PDFGLLayoutView#function-pdfclose)**()<br>close reader.  |
| void | **[PDFSetInk](com.radaee.reader.PDFGLLayoutView#function-pdfsetink)**(int code)<br>set [Ink](com.radaee.pdf.Ink) status.  |
| void | **[PDFSetPolygon](com.radaee.reader.PDFGLLayoutView#function-pdfsetpolygon)**(int code) |
| void | **[PDFSetPolyline](com.radaee.reader.PDFGLLayoutView#function-pdfsetpolyline)**(int code) |
| void | **[PDFSetRect](com.radaee.reader.PDFGLLayoutView#function-pdfsetrect)**(int code)<br>set Rect status.  |
| void | **[PDFSetEllipse](com.radaee.reader.PDFGLLayoutView#function-pdfsetellipse)**(int code)<br>set Ellipse status.  |
| void | **[PDFSetSelect](com.radaee.reader.PDFGLLayoutView#function-pdfsetselect)**()<br>set select status or end status.  |
| void | **[PDFSetNote](com.radaee.reader.PDFGLLayoutView#function-pdfsetnote)**(int code)<br>set Note status.  |
| void | **[PDFSetLine](com.radaee.reader.PDFGLLayoutView#function-pdfsetline)**(int code)<br>set Line status.  |
| void | **[PDFSetStamp](com.radaee.reader.PDFGLLayoutView#function-pdfsetstamp)**(int code)<br>set Stamp status.  |
| void | **[PDFSetEditbox](com.radaee.reader.PDFGLLayoutView#function-pdfseteditbox)**(int code)<br>set editbox status.  |
| boolean | **[PDFSetAttachment](com.radaee.reader.PDFGLLayoutView#function-pdfsetattachment)**(String attachmentPath) |
| void | **[PDFCancelAnnot](com.radaee.reader.PDFGLLayoutView#function-pdfcancelannot)**() |
| void | **[PDFRemoveAnnot](com.radaee.reader.PDFGLLayoutView#function-pdfremoveannot)**() |
| void | **[PDFEndAnnot](com.radaee.reader.PDFGLLayoutView#function-pdfendannot)**() |
| void | **[PDFPerformAnnot](com.radaee.reader.PDFGLLayoutView#function-pdfperformannot)**() |
| final void | **[PDFFindStart](com.radaee.reader.PDFGLLayoutView#function-pdffindstart)**(String key, boolean match_case, boolean whole_word) |
| final void | **[PDFFind](com.radaee.reader.PDFGLLayoutView#function-pdffind)**(int dir) |
| void | **[PDFFindEnd](com.radaee.reader.PDFGLLayoutView#function-pdffindend)**() |
| boolean | **[PDFSetSelMarkup](com.radaee.reader.PDFGLLayoutView#function-pdfsetselmarkup)**(int type) |
| [Document](com.radaee.pdf.Document) | **[PDFGetDoc](com.radaee.reader.PDFGLLayoutView#function-pdfgetdoc)**() |
| void | **[BundleSavePos](com.radaee.reader.PDFGLLayoutView#function-bundlesavepos)**(Bundle bundle) |
| void | **[BundleRestorePos](com.radaee.reader.PDFGLLayoutView#function-bundlerestorepos)**(Bundle bundle) |
| void | **[PDFGotoPage](com.radaee.reader.PDFGLLayoutView#function-pdfgotopage)**(int pageno) |
| void | **[PDFGotoDest](com.radaee.reader.PDFGLLayoutView#function-pdfgotodest)**(int[] para) |
| void | **[PDFScrolltoPage](com.radaee.reader.PDFGLLayoutView#function-pdfscrolltopage)**(int pageno) |
| void | **[PDFUndo](com.radaee.reader.PDFGLLayoutView#function-pdfundo)**() |
| void | **[PDFRedo](com.radaee.reader.PDFGLLayoutView#function-pdfredo)**() |
| boolean | **[PDFCanSave](com.radaee.reader.PDFGLLayoutView#function-pdfcansave)**() |
| boolean | **[PDFSave](com.radaee.reader.PDFGLLayoutView#function-pdfsave)**() |
| void | **[PDFUpdatePage](com.radaee.reader.PDFGLLayoutView#function-pdfupdatepage)**(int pageno) |
| void | **[PDFSetBGColor](com.radaee.reader.PDFGLLayoutView#function-pdfsetbgcolor)**(int color) |
| int | **[GetScreenX](com.radaee.reader.PDFGLLayoutView#function-getscreenx)**(float pdfX, int pageno) |
| int | **[GetScreenY](com.radaee.reader.PDFGLLayoutView#function-getscreeny)**(float pdfY, int pageno) |
| float[] | **[toPDFRect](com.radaee.reader.PDFGLLayoutView#function-topdfrect)**(float[] viewRect) |
| void | **[setReadOnly](com.radaee.reader.PDFGLLayoutView#function-setreadonly)**(boolean readonly) |
| void | **[PDFSaveView](com.radaee.reader.PDFGLLayoutView#function-pdfsaveview)**() |
| void | **[PDFRestoreView](com.radaee.reader.PDFGLLayoutView#function-pdfrestoreview)**() |
| final [GLLayout.PDFPos](com.radaee.view.GLLayout.PDFPos) | **[PDFGetPos](com.radaee.reader.PDFGLLayoutView#function-pdfgetpos)**(int x, int y) |
| void | **[onPause](com.radaee.reader.PDFGLLayoutView#function-onpause)**() |
| void | **[onResume](com.radaee.reader.PDFGLLayoutView#function-onresume)**() |

## Additional inherited members

**Public Classes inherited from [com.radaee.view.ILayoutView](com.radaee.view.ILayoutView)**

|                | Name           |
| -------------- | -------------- |
| interface | **[PDFLayoutListener](com.radaee.view.ILayoutView.PDFLayoutListener)**  |
| interface | **[IVPage](com.radaee.view.ILayoutView.IVPage)**  |


## Public Functions Documentation

### function PDFGLLayoutView

```java
public PDFGLLayoutView(
    Context context
)
```


### function PDFGLLayoutView

```java
public PDFGLLayoutView(
    Context context,
    AttributeSet attrs
)
```


### function PDFOpen

```java
public void PDFOpen(
    Document doc,
    ILayoutView.PDFLayoutListener listener
)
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


### function PDFGetView

```java
public int PDFGetView()
```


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


### function PDFSetAttachment

```java
public boolean PDFSetAttachment(
    String attachmentPath
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetAttachment](com.radaee.view.ILayoutView#function-pdfsetattachment)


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


### function PDFFind

```java
public final void PDFFind(
    int dir
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFFind](com.radaee.view.ILayoutView#function-pdffind)


### function PDFFindEnd

```java
public void PDFFindEnd()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFFindEnd](com.radaee.view.ILayoutView#function-pdffindend)


### function PDFSetSelMarkup

```java
public boolean PDFSetSelMarkup(
    int type
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFSetSelMarkup](com.radaee.view.ILayoutView#function-pdfsetselmarkup)


### function PDFGetDoc

```java
public Document PDFGetDoc()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFGetDoc](com.radaee.view.ILayoutView#function-pdfgetdoc)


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
    int[] para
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


### function PDFCanSave

```java
public boolean PDFCanSave()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFCanSave](com.radaee.view.ILayoutView#function-pdfcansave)


### function PDFSave

```java
public boolean PDFSave()
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFSave](com.radaee.view.ILayoutView#function-pdfsave)


### function PDFUpdatePage

```java
public void PDFUpdatePage(
    int pageno
)
```


**Reimplements**: [com.radaee.view.ILayoutView.PDFUpdatePage](com.radaee.view.ILayoutView#function-pdfupdatepage)


### function PDFSetBGColor

```java
public void PDFSetBGColor(
    int color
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


### function toPDFRect

```java
public float[] toPDFRect(
    float[] viewRect
)
```


### function setReadOnly

```java
public void setReadOnly(
    boolean readonly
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


### function PDFGetPos

```java
public final GLLayout.PDFPos PDFGetPos(
    int x,
    int y
)
```


### function onPause

```java
public void onPause()
```


### function onResume

```java
public void onResume()
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
---
title: com.radaee.view.ILayoutView

---

# com.radaee.view.ILayoutView





Inherited by [com.radaee.reader.PDFGLLayoutView](com.radaee.reader.PDFGLLayoutView), [com.radaee.reader.PDFLayoutView](com.radaee.reader.PDFLayoutView)

## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[PDFLayoutListener](com.radaee.view.ILayoutView.PDFLayoutListener)**  |
| interface | **[IVPage](com.radaee.view.ILayoutView.IVPage)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[PDFOpen](com.radaee.view.ILayoutView#function-pdfopen)**([Document](com.radaee.pdf.Document) doc, [PDFLayoutListener](com.radaee.view.ILayoutView.PDFLayoutListener) listener)<br>attach PDF document object to reader.  |
| void | **[PDFClose](com.radaee.view.ILayoutView#function-pdfclose)**()<br>close reader.  |
| void | **[PDFSetView](com.radaee.view.ILayoutView#function-pdfsetview)**(int vmode)<br>set view mode, it sam as Global.def_mode.  |
| void | **[PDFSetInk](com.radaee.view.ILayoutView#function-pdfsetink)**(int code)<br>set Ink status.  |
| void | **[PDFSetPolygon](com.radaee.view.ILayoutView#function-pdfsetpolygon)**(int code) |
| void | **[PDFSetPolyline](com.radaee.view.ILayoutView#function-pdfsetpolyline)**(int code) |
| void | **[PDFSetRect](com.radaee.view.ILayoutView#function-pdfsetrect)**(int code)<br>set Rect status.  |
| void | **[PDFSetEllipse](com.radaee.view.ILayoutView#function-pdfsetellipse)**(int code)<br>set Ellipse status.  |
| void | **[PDFSetSelect](com.radaee.view.ILayoutView#function-pdfsetselect)**()<br>set select status or end status.  |
| void | **[PDFSetNote](com.radaee.view.ILayoutView#function-pdfsetnote)**(int code)<br>set Note status.  |
| void | **[PDFSetLine](com.radaee.view.ILayoutView#function-pdfsetline)**(int code)<br>set Line status.  |
| void | **[PDFSetStamp](com.radaee.view.ILayoutView#function-pdfsetstamp)**(int code)<br>set Stamp status.  |
| void | **[PDFSetEditbox](com.radaee.view.ILayoutView#function-pdfseteditbox)**(int code)<br>set editbox status.  |
| boolean | **[PDFSetAttachment](com.radaee.view.ILayoutView#function-pdfsetattachment)**(String attachmentPath) |
| void | **[PDFCancelAnnot](com.radaee.view.ILayoutView#function-pdfcancelannot)**() |
| void | **[PDFRemoveAnnot](com.radaee.view.ILayoutView#function-pdfremoveannot)**() |
| void | **[PDFEndAnnot](com.radaee.view.ILayoutView#function-pdfendannot)**() |
| void | **[PDFPerformAnnot](com.radaee.view.ILayoutView#function-pdfperformannot)**() |
| void | **[PDFFindStart](com.radaee.view.ILayoutView#function-pdffindstart)**(String key, boolean match_case, boolean whole_word) |
| void | **[PDFFind](com.radaee.view.ILayoutView#function-pdffind)**(int dir) |
| void | **[PDFFindEnd](com.radaee.view.ILayoutView#function-pdffindend)**() |
| boolean | **[PDFSetSelMarkup](com.radaee.view.ILayoutView#function-pdfsetselmarkup)**(int type) |
| [Document](com.radaee.pdf.Document) | **[PDFGetDoc](com.radaee.view.ILayoutView#function-pdfgetdoc)**() |
| void | **[BundleSavePos](com.radaee.view.ILayoutView#function-bundlesavepos)**(Bundle bundle) |
| void | **[BundleRestorePos](com.radaee.view.ILayoutView#function-bundlerestorepos)**(Bundle bundle) |
| void | **[PDFGotoPage](com.radaee.view.ILayoutView#function-pdfgotopage)**(int pageno) |
| void | **[PDFGotoDest](com.radaee.view.ILayoutView#function-pdfgotodest)**(int[] para) |
| void | **[PDFScrolltoPage](com.radaee.view.ILayoutView#function-pdfscrolltopage)**(int pageno) |
| void | **[PDFUndo](com.radaee.view.ILayoutView#function-pdfundo)**() |
| void | **[PDFRedo](com.radaee.view.ILayoutView#function-pdfredo)**() |
| boolean | **[PDFCanSave](com.radaee.view.ILayoutView#function-pdfcansave)**() |
| boolean | **[PDFSave](com.radaee.view.ILayoutView#function-pdfsave)**() |
| void | **[PDFUpdatePage](com.radaee.view.ILayoutView#function-pdfupdatepage)**(int pageno) |
| int | **[GetScreenX](com.radaee.view.ILayoutView#function-getscreenx)**(float pdfX, int pageno) |
| int | **[GetScreenY](com.radaee.view.ILayoutView#function-getscreeny)**(float pdfY, int pageno) |

## Public Functions Documentation

### function PDFOpen

```java
public void PDFOpen(
    Document doc,
    PDFLayoutListener listener
)
```

attach PDF document object to reader. 

**Parameters**: 

  * **doc** PDF [Document](com.radaee.pdf.Document) object 
  * **listener** callback listener. 


and initialize reader 


### function PDFClose

```java
public void PDFClose()
```

close reader. 

**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFClose](com.radaee.reader.PDFGLLayoutView#function-pdfclose), [com.radaee.reader.PDFLayoutView.PDFClose](com.radaee.reader.PDFLayoutView#function-pdfclose)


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


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetView](com.radaee.reader.PDFGLLayoutView#function-pdfsetview), [com.radaee.reader.PDFLayoutView.PDFSetView](com.radaee.reader.PDFLayoutView#function-pdfsetview)


### function PDFSetInk

```java
public void PDFSetInk(
    int code
)
```

set Ink status. 

**Parameters**: 

  * **code** 

 0: set to Ink status

 1: end and confirm Ink status

 2: cancel Ink status 


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetInk](com.radaee.reader.PDFGLLayoutView#function-pdfsetink), [com.radaee.reader.PDFLayoutView.PDFSetInk](com.radaee.reader.PDFLayoutView#function-pdfsetink)


### function PDFSetPolygon

```java
public void PDFSetPolygon(
    int code
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetPolygon](com.radaee.reader.PDFGLLayoutView#function-pdfsetpolygon), [com.radaee.reader.PDFLayoutView.PDFSetPolygon](com.radaee.reader.PDFLayoutView#function-pdfsetpolygon)


### function PDFSetPolyline

```java
public void PDFSetPolyline(
    int code
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetPolyline](com.radaee.reader.PDFGLLayoutView#function-pdfsetpolyline), [com.radaee.reader.PDFLayoutView.PDFSetPolyline](com.radaee.reader.PDFLayoutView#function-pdfsetpolyline)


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


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetRect](com.radaee.reader.PDFGLLayoutView#function-pdfsetrect), [com.radaee.reader.PDFLayoutView.PDFSetRect](com.radaee.reader.PDFLayoutView#function-pdfsetrect)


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


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetEllipse](com.radaee.reader.PDFGLLayoutView#function-pdfsetellipse), [com.radaee.reader.PDFLayoutView.PDFSetEllipse](com.radaee.reader.PDFLayoutView#function-pdfsetellipse)


### function PDFSetSelect

```java
public void PDFSetSelect()
```

set select status or end status. 

**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetSelect](com.radaee.reader.PDFGLLayoutView#function-pdfsetselect), [com.radaee.reader.PDFLayoutView.PDFSetSelect](com.radaee.reader.PDFLayoutView#function-pdfsetselect)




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


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetNote](com.radaee.reader.PDFGLLayoutView#function-pdfsetnote), [com.radaee.reader.PDFLayoutView.PDFSetNote](com.radaee.reader.PDFLayoutView#function-pdfsetnote)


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


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetLine](com.radaee.reader.PDFGLLayoutView#function-pdfsetline), [com.radaee.reader.PDFLayoutView.PDFSetLine](com.radaee.reader.PDFLayoutView#function-pdfsetline)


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


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetStamp](com.radaee.reader.PDFGLLayoutView#function-pdfsetstamp), [com.radaee.reader.PDFLayoutView.PDFSetStamp](com.radaee.reader.PDFLayoutView#function-pdfsetstamp)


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


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetEditbox](com.radaee.reader.PDFGLLayoutView#function-pdfseteditbox), [com.radaee.reader.PDFLayoutView.PDFSetEditbox](com.radaee.reader.PDFLayoutView#function-pdfseteditbox)


### function PDFSetAttachment

```java
public boolean PDFSetAttachment(
    String attachmentPath
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetAttachment](com.radaee.reader.PDFGLLayoutView#function-pdfsetattachment), [com.radaee.reader.PDFLayoutView.PDFSetAttachment](com.radaee.reader.PDFLayoutView#function-pdfsetattachment)


### function PDFCancelAnnot

```java
public void PDFCancelAnnot()
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFCancelAnnot](com.radaee.reader.PDFGLLayoutView#function-pdfcancelannot), [com.radaee.reader.PDFLayoutView.PDFCancelAnnot](com.radaee.reader.PDFLayoutView#function-pdfcancelannot)


### function PDFRemoveAnnot

```java
public void PDFRemoveAnnot()
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFRemoveAnnot](com.radaee.reader.PDFGLLayoutView#function-pdfremoveannot), [com.radaee.reader.PDFLayoutView.PDFRemoveAnnot](com.radaee.reader.PDFLayoutView#function-pdfremoveannot)


### function PDFEndAnnot

```java
public void PDFEndAnnot()
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFEndAnnot](com.radaee.reader.PDFGLLayoutView#function-pdfendannot), [com.radaee.reader.PDFLayoutView.PDFEndAnnot](com.radaee.reader.PDFLayoutView#function-pdfendannot)


### function PDFPerformAnnot

```java
public void PDFPerformAnnot()
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFPerformAnnot](com.radaee.reader.PDFGLLayoutView#function-pdfperformannot), [com.radaee.reader.PDFLayoutView.PDFPerformAnnot](com.radaee.reader.PDFLayoutView#function-pdfperformannot)


### function PDFFindStart

```java
public void PDFFindStart(
    String key,
    boolean match_case,
    boolean whole_word
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFFindStart](com.radaee.reader.PDFGLLayoutView#function-pdffindstart), [com.radaee.reader.PDFLayoutView.PDFFindStart](com.radaee.reader.PDFLayoutView#function-pdffindstart)


### function PDFFind

```java
public void PDFFind(
    int dir
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFFind](com.radaee.reader.PDFGLLayoutView#function-pdffind), [com.radaee.reader.PDFLayoutView.PDFFind](com.radaee.reader.PDFLayoutView#function-pdffind)


### function PDFFindEnd

```java
public void PDFFindEnd()
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFFindEnd](com.radaee.reader.PDFGLLayoutView#function-pdffindend), [com.radaee.reader.PDFLayoutView.PDFFindEnd](com.radaee.reader.PDFLayoutView#function-pdffindend)


### function PDFSetSelMarkup

```java
public boolean PDFSetSelMarkup(
    int type
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSetSelMarkup](com.radaee.reader.PDFGLLayoutView#function-pdfsetselmarkup), [com.radaee.reader.PDFLayoutView.PDFSetSelMarkup](com.radaee.reader.PDFLayoutView#function-pdfsetselmarkup)


### function PDFGetDoc

```java
public Document PDFGetDoc()
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFGetDoc](com.radaee.reader.PDFGLLayoutView#function-pdfgetdoc), [com.radaee.reader.PDFLayoutView.PDFGetDoc](com.radaee.reader.PDFLayoutView#function-pdfgetdoc)


### function BundleSavePos

```java
public void BundleSavePos(
    Bundle bundle
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.BundleSavePos](com.radaee.reader.PDFGLLayoutView#function-bundlesavepos), [com.radaee.reader.PDFLayoutView.BundleSavePos](com.radaee.reader.PDFLayoutView#function-bundlesavepos)


### function BundleRestorePos

```java
public void BundleRestorePos(
    Bundle bundle
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.BundleRestorePos](com.radaee.reader.PDFGLLayoutView#function-bundlerestorepos), [com.radaee.reader.PDFLayoutView.BundleRestorePos](com.radaee.reader.PDFLayoutView#function-bundlerestorepos)


### function PDFGotoPage

```java
public void PDFGotoPage(
    int pageno
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFGotoPage](com.radaee.reader.PDFGLLayoutView#function-pdfgotopage), [com.radaee.reader.PDFLayoutView.PDFGotoPage](com.radaee.reader.PDFLayoutView#function-pdfgotopage)


### function PDFGotoDest

```java
public void PDFGotoDest(
    int[] para
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFGotoDest](com.radaee.reader.PDFGLLayoutView#function-pdfgotodest), [com.radaee.reader.PDFLayoutView.PDFGotoDest](com.radaee.reader.PDFLayoutView#function-pdfgotodest)


### function PDFScrolltoPage

```java
public void PDFScrolltoPage(
    int pageno
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFScrolltoPage](com.radaee.reader.PDFGLLayoutView#function-pdfscrolltopage), [com.radaee.reader.PDFLayoutView.PDFScrolltoPage](com.radaee.reader.PDFLayoutView#function-pdfscrolltopage)


### function PDFUndo

```java
public void PDFUndo()
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFUndo](com.radaee.reader.PDFGLLayoutView#function-pdfundo), [com.radaee.reader.PDFLayoutView.PDFUndo](com.radaee.reader.PDFLayoutView#function-pdfundo)


### function PDFRedo

```java
public void PDFRedo()
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFRedo](com.radaee.reader.PDFGLLayoutView#function-pdfredo), [com.radaee.reader.PDFLayoutView.PDFRedo](com.radaee.reader.PDFLayoutView#function-pdfredo)


### function PDFCanSave

```java
public boolean PDFCanSave()
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFCanSave](com.radaee.reader.PDFGLLayoutView#function-pdfcansave), [com.radaee.reader.PDFLayoutView.PDFCanSave](com.radaee.reader.PDFLayoutView#function-pdfcansave)


### function PDFSave

```java
public boolean PDFSave()
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFSave](com.radaee.reader.PDFGLLayoutView#function-pdfsave), [com.radaee.reader.PDFLayoutView.PDFSave](com.radaee.reader.PDFLayoutView#function-pdfsave)


### function PDFUpdatePage

```java
public void PDFUpdatePage(
    int pageno
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.PDFUpdatePage](com.radaee.reader.PDFGLLayoutView#function-pdfupdatepage), [com.radaee.reader.PDFLayoutView.PDFUpdatePage](com.radaee.reader.PDFLayoutView#function-pdfupdatepage)


### function GetScreenX

```java
public int GetScreenX(
    float pdfX,
    int pageno
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.GetScreenX](com.radaee.reader.PDFGLLayoutView#function-getscreenx), [com.radaee.reader.PDFLayoutView.GetScreenX](com.radaee.reader.PDFLayoutView#function-getscreenx)


### function GetScreenY

```java
public int GetScreenY(
    float pdfY,
    int pageno
)
```


**Reimplemented by**: [com.radaee.reader.PDFGLLayoutView.GetScreenY](com.radaee.reader.PDFGLLayoutView#function-getscreeny), [com.radaee.reader.PDFLayoutView.GetScreenY](com.radaee.reader.PDFLayoutView#function-getscreeny)


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
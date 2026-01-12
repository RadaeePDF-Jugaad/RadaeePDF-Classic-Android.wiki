---
title: com.radaee.pdf.Page
summary: class for PDF Page. 

---

# com.radaee.pdf.Page



class for PDF [Page]().  [More...](#detailed-description)

Inherited by [com.radaee.pdf.SuperPage](com.radaee.pdf.SuperPage)

## Public Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Annotation](com.radaee.pdf.Page.Annotation)**  |
| class | **[Finder](com.radaee.pdf.Page.Finder)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| final [Ref](com.radaee.pdf.adv.Ref) | **[Advance_GetRef](com.radaee.pdf.Page#function-advance-getref)**()<br>advanced function to get reference of [Page](com.radaee.pdf.Page) object.  |
| final void | **[Advance_Reload](com.radaee.pdf.Page#function-advance-reload)**()<br>advanced function to reload page object, after advanced methods update [Page](com.radaee.pdf.Page) object data.  |
| final float[] | **[GetCropBox](com.radaee.pdf.Page#function-getcropbox)**()<br>get rotated CropBox, this method need an any type of license.  |
| final float[] | **[GetMediaBox](com.radaee.pdf.Page#function-getmediabox)**()<br>get rotated MediaBox, this method need an any type of license.  |
| final float[] | **[GetContentBox](com.radaee.pdf.Page#function-getcontentbox)**()<br>get content box of page.  |
| final boolean | **[AddAnnot](com.radaee.pdf.Page#function-addannot)**(long ref) |
| final boolean | **[AddAnnot](com.radaee.pdf.Page#function-addannot)**(long ref, int index) |
| int | **[Sign](com.radaee.pdf.Page#function-sign)**([Document.DocForm](com.radaee.pdf.Document.DocForm) form, float[] rect, String cert_file, String pswd, String name, String reason, String location, String contact)<br>[Sign]() and save the PDF file.  |
| void | **[Close](com.radaee.pdf.Page#function-close)**()<br>Close page object and free memory.  |
| final void | **[RenderPrepare](com.radaee.pdf.Page#function-renderprepare)**([DIB](com.radaee.pdf.DIB) dib)<br>prepare to render.  |
| final void | **[RenderPrepare](com.radaee.pdf.Page#function-renderprepare)**(Bitmap bmp)<br>same as RenderPrepare(null);  |
| final boolean | **[Render](com.radaee.pdf.Page#function-render)**([DIB](com.radaee.pdf.DIB) dib, [Matrix](com.radaee.pdf.Matrix) mat)<br>render page to dib object.  |
| final boolean | **[RenderToBmp](com.radaee.pdf.Page#function-rendertobmp)**(Bitmap bitmap, [Matrix](com.radaee.pdf.Matrix) mat)<br>render page to Bitmap object directly.  |
| final boolean | **[RenderToGrayBmp](com.radaee.pdf.Page#function-rendertograybmp)**(Bitmap bitmap, [Matrix](com.radaee.pdf.Matrix) mat)<br>render page to ALPHA_8 Bitmap object  |
| final boolean | **[RenderToBuf](com.radaee.pdf.Page#function-rendertobuf)**(int[] data, int w, int h, [Matrix](com.radaee.pdf.Matrix) mat)<br>render page to int array directly.  |
| final boolean | **[Render_Normal](com.radaee.pdf.Page#function-render-normal)**([DIB](com.radaee.pdf.DIB) dib, [Matrix](com.radaee.pdf.Matrix) mat)<br>render to page in normal quality  |
| final void | **[RenderCancel](com.radaee.pdf.Page#function-rendercancel)**()<br>set page status to cancelled and cancel render function.  |
| final boolean | **[RenderThumb](com.radaee.pdf.Page#function-renderthumb)**(Bitmap bmp)<br>render thumb image to Bitmap object.  |
| final boolean | **[RenderThumbToDIB](com.radaee.pdf.Page#function-renderthumbtodib)**([DIB](com.radaee.pdf.DIB) dib) |
| final boolean | **[RenderThumbToBuf](com.radaee.pdf.Page#function-renderthumbtobuf)**(int[] data, int w, int h)<br>render thumb image to int array object.  |
| final boolean | **[RenderIsFinished](com.radaee.pdf.Page#function-renderisfinished)**()<br>check if page rendering is finished.  |
| final void | **[ObjsStart](com.radaee.pdf.Page#function-objsstart)**()<br>get text objects to memory.  |
| final String | **[ObjsGetString](com.radaee.pdf.Page#function-objsgetstring)**(int from, int to)<br>get string from range.  |
| final int | **[ObjsAlignWord](com.radaee.pdf.Page#function-objsalignword)**(int from, int dir)<br>get index aligned by word.  |
| final void | **[ObjsGetCharRect](com.radaee.pdf.Page#function-objsgetcharrect)**(int index, float[] vals)<br>get char's box in PDF coordinate system, this can be invoked after ObjsStart  |
| String | **[ObjsGetCharFontName](com.radaee.pdf.Page#function-objsgetcharfontname)**(int index)<br>get char's font name.  |
| final int | **[ObjsGetCharCount](com.radaee.pdf.Page#function-objsgetcharcount)**()<br>get chars count in this page.  |
| final int | **[ObjsGetCharIndex](com.radaee.pdf.Page#function-objsgetcharindex)**(float[] pt)<br>get char index nearest to point  |
| [Finder](com.radaee.pdf.Page.Finder) | **[FindOpen](com.radaee.pdf.Page#function-findopen)**(String str, boolean match_case, boolean whole_word)<br>create a find session.  |
| [Finder](com.radaee.pdf.Page.Finder) | **[FindOpen](com.radaee.pdf.Page#function-findopen)**(String str, boolean match_case, boolean whole_word, boolean skip_blank)<br>create a find session.  |
| final int | **[GetRotate](com.radaee.pdf.Page#function-getrotate)**()<br>get rotate degree for page, example: 0 or 90  |
| final int | **[GetAnnotCount](com.radaee.pdf.Page#function-getannotcount)**()<br>get annotations count in this page.  |
| [Annotation](com.radaee.pdf.Page.Annotation) | **[GetAnnot](com.radaee.pdf.Page#function-getannot)**(int index)<br>get annotations by index.  |
| [Annotation](com.radaee.pdf.Page.Annotation) | **[GetAnnotFromPoint](com.radaee.pdf.Page#function-getannotfrompoint)**(float x, float y)<br>get annotation by PDF point.  |
| [Annotation](com.radaee.pdf.Page.Annotation) | **[GetAnnotByName](com.radaee.pdf.Page#function-getannotbyname)**(String name)<br>get annotation by name.  |
| final boolean | **[AddAnnotGoto](com.radaee.pdf.Page#function-addannotgoto)**(float[] rect, int pageno, float top)<br>add goto-page link to page.  |
| final boolean | **[AddAnnotURI](com.radaee.pdf.Page#function-addannoturi)**(float[] rect, String uri)<br>add URL link to page.  |
| final boolean | **[AddAnnotStamp](com.radaee.pdf.Page#function-addannotstamp)**(float[] rect, int icon)<br>add an Rubber Stamp to page.  |
| final boolean | **[AddAnnotInk](com.radaee.pdf.Page#function-addannotink)**([Matrix](com.radaee.pdf.Matrix) mat, [Ink](com.radaee.pdf.Ink) ink, float orgx, float orgy)<br>add hand-writing to page.  |
| final boolean | **[AddAnnotHWriting](com.radaee.pdf.Page#function-addannothwriting)**([Matrix](com.radaee.pdf.Matrix) mat, [HWriting](com.radaee.pdf.HWriting) hwriting, float orgx, float orgy)<br>add hand-writing to page.  |
| final boolean | **[AddAnnotGlyph](com.radaee.pdf.Page#function-addannotglyph)**([Matrix](com.radaee.pdf.Matrix) mat, [Path](com.radaee.pdf.Path) path, int color, boolean winding)<br>add a user-defined glyph to page.  |
| final boolean | **[AddAnnotRect](com.radaee.pdf.Page#function-addannotrect)**([Matrix](com.radaee.pdf.Matrix) mat, float[] rect, float width, int color, int fill_color)<br>add rectangle to page.  |
| final boolean | **[AddAnnotLine](com.radaee.pdf.Page#function-addannotline)**([Matrix](com.radaee.pdf.Matrix) mat, float[] pt1, float[] pt2, int style1, int style2, float width, int color, int fill_color)<br>add line to page.  |
| final boolean | **[AddAnnotEllipse](com.radaee.pdf.Page#function-addannotellipse)**([Matrix](com.radaee.pdf.Matrix) mat, float[] rect, float width, int color, int fill_color)<br>add ellipse to page.  |
| final boolean | **[AddAnnotPopup](com.radaee.pdf.Page#function-addannotpopup)**([Annotation](com.radaee.pdf.Page.Annotation) parent, float[] rect, boolean open) |
| boolean | **[AddAnnotMarkup](com.radaee.pdf.Page#function-addannotmarkup)**([Matrix](com.radaee.pdf.Matrix) mat, float[] rects, int type)<br>add a text-markup annotation to page.  |
| final boolean | **[AddAnnotInk](com.radaee.pdf.Page#function-addannotink)**([Ink](com.radaee.pdf.Ink) ink)<br>add hand-writing to page.  |
| final boolean | **[AddAnnotLine](com.radaee.pdf.Page#function-addannotline)**(float[] pt1, float[] pt2, int style1, int style2, float width, int color, int icolor)<br>add line to page.  |
| final boolean | **[AddAnnotRect](com.radaee.pdf.Page#function-addannotrect)**(float[] rect, float width, int color, int fill_color)<br>add rectangle to page.  |
| final boolean | **[AddAnnotEllipse](com.radaee.pdf.Page#function-addannotellipse)**(float[] rect, float width, int color, int fill_color)<br>add ellipse to page.  |
| final boolean | **[AddAnnotEditbox](com.radaee.pdf.Page#function-addannoteditbox)**(float[] rect, int line_clr, float line_w, int fill_clr, float tsize, int text_clr)<br>add an edit-box on page.  |
| final boolean | **[AddAnnotPolygon](com.radaee.pdf.Page#function-addannotpolygon)**([Path](com.radaee.pdf.Path) path, int color, int fill_color, float width)<br>add polygon to page.  |
| final boolean | **[AddAnnotPolyline](com.radaee.pdf.Page#function-addannotpolyline)**([Path](com.radaee.pdf.Path) path, int style1, int style2, int color, int fill_color, float width)<br>add polyline to page.  |
| boolean | **[AddAnnotMarkup](com.radaee.pdf.Page#function-addannotmarkup)**(int cindex1, int cindex2, int type)<br>add a text-markup annotation to page.  |
| final boolean | **[AddAnnotBitmap](com.radaee.pdf.Page#function-addannotbitmap)**([DocImage](com.radaee.pdf.Document.DocImage) image, float[] rect)<br>add a bitmap object as an annotation to page.  |
| final boolean | **[AddAnnotAttachment](com.radaee.pdf.Page#function-addannotattachment)**(String path, int icon, float[] rect)<br>add a file as an attachment to page.  |
| final boolean | **[AddAnnotRichMedia](com.radaee.pdf.Page#function-addannotrichmedia)**(String path_player, String path_content, int type, [DocImage](com.radaee.pdf.Document.DocImage) image, float[] rect)<br>add a RichMedia annotation to page.  |
| final boolean | **[AddAnnotText](com.radaee.pdf.Page#function-addannottext)**(float[] pt)<br>add a sticky text annotation to page.  |
| final boolean | **[AddAnnotEditbox](com.radaee.pdf.Page#function-addannoteditbox)**([Matrix](com.radaee.pdf.Matrix) mat, float[] rect, int line_clr, float line_w, int fill_clr, int text_clr, float tsize)<br>add an edit-box on page.  |
| final float | **[ReflowStart](com.radaee.pdf.Page#function-reflowstart)**(float width, float scale, boolean enable_images)<br>Start Reflow.  |
| final boolean | **[Reflow](com.radaee.pdf.Page#function-reflow)**([DIB](com.radaee.pdf.DIB) dib, float orgx, float orgy)<br>Reflow to dib.  |
| final boolean | **[ReflowToBmp](com.radaee.pdf.Page#function-reflowtobmp)**(Bitmap bitmap, float orgx, float orgy)<br>Reflow to Bitmap object.  |
| final int | **[ReflowGetParaCount](com.radaee.pdf.Page#function-reflowgetparacount)**()<br>get reflow paragraph count.  |
| final int | **[ReflowGetCharCount](com.radaee.pdf.Page#function-reflowgetcharcount)**(int iparagraph)<br>get one paragraph's char count.  |
| final float | **[ReflowGetCharWidth](com.radaee.pdf.Page#function-reflowgetcharwidth)**(int iparagraph, int ichar)<br>get char's font width.  |
| final float | **[ReflowGetCharHeight](com.radaee.pdf.Page#function-reflowgetcharheight)**(int iparagraph, int ichar)<br>get char's font height.  |
| final int | **[ReflowGetCharColor](com.radaee.pdf.Page#function-reflowgetcharcolor)**(int iparagraph, int ichar)<br>get char's fill color for display.  |
| final int | **[ReflowGetCharUnicode](com.radaee.pdf.Page#function-reflowgetcharunicode)**(int iparagraph, int ichar)<br>get char's unicode value.  |
| final String | **[ReflowGetCharFont](com.radaee.pdf.Page#function-reflowgetcharfont)**(int iparagraph, int ichar)<br>get char's font name.  |
| final void | **[ReflowGetCharRect](com.radaee.pdf.Page#function-reflowgetcharrect)**(int iparagraph, int ichar, int orgx, int orgy, float[] rect)<br>get char's bound box.  |
| String | **[ReflowGetText](com.radaee.pdf.Page#function-reflowgettext)**(int iparagraph1, int ichar1, int iparagraph2, int ichar2)<br>get text from range.  |
| [ResFont](com.radaee.pdf.ResFont) | **[AddResFont](com.radaee.pdf.Page#function-addresfont)**([DocFont](com.radaee.pdf.Document.DocFont) font)<br>add a font as resource of this page.  |
| [ResImage](com.radaee.pdf.ResImage) | **[AddResImage](com.radaee.pdf.Page#function-addresimage)**([DocImage](com.radaee.pdf.Document.DocImage) image)<br>add an image as resource of this page.  |
| [ResGState](com.radaee.pdf.ResGState) | **[AddResGState](com.radaee.pdf.Page#function-addresgstate)**([DocGState](com.radaee.pdf.Document.DocGState) gstate)<br>add GraphicState as resource of this page.  |
| [ResForm](com.radaee.pdf.ResForm) | **[AddResForm](com.radaee.pdf.Page#function-addresform)**([DocForm](com.radaee.pdf.Document.DocForm) form)<br>add Form as resource of this page.  |
| boolean | **[AddContent](com.radaee.pdf.Page#function-addcontent)**([PageContent](com.radaee.pdf.PageContent) content, boolean flush)<br>add content stream to this page.  |
| boolean | **[CopyAnnot](com.radaee.pdf.Page#function-copyannot)**([Annotation](com.radaee.pdf.Page.Annotation) annot, float[] rect)<br>clone an annotation object to this page.  |
| boolean | **[FlatAnnots](com.radaee.pdf.Page#function-flatannots)**()<br>remove all annotations and display it as normal content on page.  |
| boolean | **[ImportAnnot](com.radaee.pdf.Page#function-importannot)**(float[] rect, byte[] data)<br>import annotation from memory(byte array)   a premium license is required for this method.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.pdf.Page#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.Page#variable-hand)**  |
| [Document](com.radaee.pdf.Document) | **[m_doc](com.radaee.pdf.Page#variable-m-doc)**  |

## Detailed Description

```java
public class com.radaee.pdf.Page;
```

class for PDF [Page](). 

**Author**: Radaee 

**Version**: 1.1 
## Public Functions Documentation

### function Advance_GetRef

```java
public final Ref Advance_GetRef()
```

advanced function to get reference of [Page](com.radaee.pdf.Page) object. 

**Return**: reference 



 this method require premium license. 


### function Advance_Reload

```java
public final void Advance_Reload()
```

advanced function to reload page object, after advanced methods update [Page](com.radaee.pdf.Page) object data. 



 all annotations return from [Page.GetAnnot()](com.radaee.pdf.Page#function-getannot) or [Page.GetAnnotFromPoint()](com.radaee.pdf.Page#function-getannotfrompoint) shall not available. after this method invoked.

 this method require premium license. 


### function GetCropBox

```java
public final float[] GetCropBox()
```

get rotated CropBox, this method need an any type of license. 

**Return**: float array as [left, top, right, bottom] in PDF coordinate. 

### function GetMediaBox

```java
public final float[] GetMediaBox()
```

get rotated MediaBox, this method need an any type of license. 

**Return**: float array as [left, top, right, bottom] in PDF coordinate. 

### function GetContentBox

```java
public final float[] GetContentBox()
```

get content box of page. 

**Return**: float array as [left, top, right, bottom] in PDF coordinate, or null if failed. 

this method will render whole page, and then scan pixels to get box of page content. 


### function AddAnnot

```java
public final boolean AddAnnot(
    long ref
)
```


### function AddAnnot

```java
public final boolean AddAnnot(
    long ref,
    int index
)
```


### function Sign

```java
public int Sign(
    Document.DocForm form,
    float[] rect,
    String cert_file,
    String pswd,
    String name,
    String reason,
    String location,
    String contact
)
```

[Sign]() and save the PDF file. 

**Parameters**: 

  * **form** appearance for sign field. 
  * **rect** rectangle for sign field 
  * **cert_file** a cert file like .p12 or .pfx file, DER encoded cert file. 
  * **pswd** password to open cert file. 
  * **name** signer name string. 
  * **reason** sign reason will write to signature. 
  * **location** signature location will write to signature. 
  * **contact** contact info will write to signature. 


**Return**: 0 mean OK

 -1: generate parameters error.

 -2: it is not signature field, or field has already signed.

 -3: invalid annotation data.

 -4: save PDF file failed.

 -5: cert file open failed. 



 this method required premium license, and signed feature native libs, which has bigger size. 


### function Close

```java
public void Close()
```

Close page object and free memory. 

**Reimplemented by**: [com.radaee.pdf.SuperPage.Close](com.radaee.pdf.SuperPage#function-close)


### function RenderPrepare

```java
public final void RenderPrepare(
    DIB dib
)
```

prepare to render. 

**Parameters**: 

  * **dib** [DIB](com.radaee.pdf.DIB) object to render. get from Global.dibGet() or null. 


it reset dib pixels to white value, and reset page status.

 if dib is null, only to reset page status. 


### function RenderPrepare

```java
public final void RenderPrepare(
    Bitmap bmp
)
```

same as RenderPrepare(null); 

### function Render

```java
public final boolean Render(
    DIB dib,
    Matrix mat
)
```

render page to dib object. 

**Parameters**: 

  * **dib** [DIB](com.radaee.pdf.DIB) object to render. obtained by Global.dibGet(). 
  * **mat** [Matrix](com.radaee.pdf.Matrix) object define scale, rotate, translate operations. 


**Return**: true or false. 

this function returned for cancelled or finished.

before render, you need invoke RenderPrepare. 


### function RenderToBmp

```java
public final boolean RenderToBmp(
    Bitmap bitmap,
    Matrix mat
)
```

render page to Bitmap object directly. 

**Parameters**: 

  * **bitmap** Bitmap object to render. 
  * **mat** [Matrix](com.radaee.pdf.Matrix) object define scale, rotate, translate operations. 


**Return**: true or false. 

this function returned for cancelled or finished.

 before render, you need erase Bitmap object. 


### function RenderToGrayBmp

```java
public final boolean RenderToGrayBmp(
    Bitmap bitmap,
    Matrix mat
)
```

render page to ALPHA_8 Bitmap object 

**Parameters**: 

  * **bitmap** Bitmap object with ALPHA_8 format. 
  * **mat** [Matrix](com.radaee.pdf.Matrix) object define scale, rotate, translate operations. 


**Return**: true or false. 

### function RenderToBuf

```java
public final boolean RenderToBuf(
    int[] data,
    int w,
    int h,
    Matrix mat
)
```

render page to int array directly. 

**Parameters**: 

  * **data** int array store as pixels, must length as w * h, each element formated as 0xAARRGGBB 
  * **w** width. 
  * **h** height. 
  * **mat** [Matrix](com.radaee.pdf.Matrix) object define scale, rotate, translate operations. 


**Return**: true or false. 

this function returned for cancelled or finished.

 before render, you need erase int array object. 


### function Render_Normal

```java
public final boolean Render_Normal(
    DIB dib,
    Matrix mat
)
```

render to page in normal quality 

**Parameters**: 

  * **dib** same as Render function 
  * **mat** same as Render function 


### function RenderCancel

```java
public final void RenderCancel()
```

set page status to cancelled and cancel render function. 

### function RenderThumb

```java
public final boolean RenderThumb(
    Bitmap bmp
)
```

render thumb image to Bitmap object. 

**Parameters**: 

  * **bmp** Bitmap to render 


**Return**: true if the page has thumb image, or false. 



 the image always scale and displayed in center of Bitmap.


### function RenderThumbToDIB

```java
public final boolean RenderThumbToDIB(
    DIB dib
)
```


### function RenderThumbToBuf

```java
public final boolean RenderThumbToBuf(
    int[] data,
    int w,
    int h
)
```

render thumb image to int array object. 

**Parameters**: 

  * **data** int array store as pixels, must length as w * h, each element formated as 0xAARRGGBB 
  * **w** 
  * **h** 


**Return**: 



 the image always scale and displayed in center of Bitmap.


### function RenderIsFinished

```java
public final boolean RenderIsFinished()
```

check if page rendering is finished. 

**Return**: true or false 

### function ObjsStart

```java
public final void ObjsStart()
```

get text objects to memory. 



 a standard license is required for this method 


### function ObjsGetString

```java
public final String ObjsGetString(
    int from,
    int to
)
```

get string from range. 

**Parameters**: 

  * **from** 0 based unicode index. 
  * **to** 0 based unicode index. 


**Return**: string or null. 

this can be invoked after ObjsStart 


### function ObjsAlignWord

```java
public final int ObjsAlignWord(
    int from,
    int dir
)
```

get index aligned by word. 

**Parameters**: 

  * **from** 0 based unicode index. 
  * **dir** if dir < 0, get start index of the word. otherwise get last index of the word. 


**Return**: new index value. 

this can be invoked after ObjsStart 


### function ObjsGetCharRect

```java
public final void ObjsGetCharRect(
    int index,
    float[] vals
)
```

get char's box in PDF coordinate system, this can be invoked after ObjsStart 

**Parameters**: 

  * **index** 0 based unicode index. 
  * **vals** return 4 elements for PDF rectangle. 


### function ObjsGetCharFontName

```java
public String ObjsGetCharFontName(
    int index
)
```

get char's font name. 

**Parameters**: 

  * **index** 0 based unicode index. 


**Return**: font name, may be null. 

this can be invoked after ObjsStart 


### function ObjsGetCharCount

```java
public final int ObjsGetCharCount()
```

get chars count in this page. 

**Return**: count or 0 if ObjsStart not invoked. 

this can be invoked after ObjsStart

 a standard license is required for this method 


### function ObjsGetCharIndex

```java
public final int ObjsGetCharIndex(
    float[] pt
)
```

get char index nearest to point 

**Parameters**: 

  * **pt** point as [x,y] in PDF coordinate. 


**Return**: char index or -1 failed. 

### function FindOpen

```java
public Finder FindOpen(
    String str,
    boolean match_case,
    boolean whole_word
)
```

create a find session. 

**Parameters**: 

  * **str** key string to find. 
  * **match_case** match case? 
  * **whole_word** match whole word? 


**Return**: handle of find session, or 0 if no found. 

this can be invoked after ObjsStart 


### function FindOpen

```java
public Finder FindOpen(
    String str,
    boolean match_case,
    boolean whole_word,
    boolean skip_blank
)
```

create a find session. 

**Parameters**: 

  * **str** key string to find. 
  * **match_case** match case? 
  * **whole_word** match whole word? 
  * **skip_blank** skip blank? 


**Return**: handle of find session, or 0 if no found. 

this can be invoked after ObjsStart

 this function treats line break as blank char. 


### function GetRotate

```java
public final int GetRotate()
```

get rotate degree for page, example: 0 or 90 

**Return**: rotate degree for page 

### function GetAnnotCount

```java
public final int GetAnnotCount()
```

get annotations count in this page. 

**Return**: count 



 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function GetAnnot

```java
public Annotation GetAnnot(
    int index
)
```

get annotations by index. 

**Parameters**: 

  * **index** 0 based index value. range:[0, [GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount)-1] 


**Return**: handle of annotation, valid until Close invoked. 



 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function GetAnnotFromPoint

```java
public Annotation GetAnnotFromPoint(
    float x,
    float y
)
```

get annotation by PDF point. 

**Parameters**: 

  * **x** x value in PDF coordinate system. 
  * **y** y value in PDF coordinate system. 


**Return**: [Annotation](com.radaee.pdf.Page.Annotation) object, valid until [Page.Close](com.radaee.pdf.Page#function-close) invoked. 



 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function GetAnnotByName

```java
public Annotation GetAnnotByName(
    String name
)
```

get annotation by name. 

**Parameters**: 

  * **name** name string in "NM" entry of annotation. 


**Return**: [Annotation](com.radaee.pdf.Page.Annotation) object, valid until [Page.Close](com.radaee.pdf.Page#function-close) invoked. 



 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotGoto

```java
public final boolean AddAnnotGoto(
    float[] rect,
    int pageno,
    float top
)
```

add goto-page link to page. 

**Parameters**: 

  * **rect** link area rect [left, top, right, bottom] in PDF coordinate. 
  * **pageno** 0 based pageno to goto. 
  * **top** y coordinate in PDF coordinate, page.height is top of page. and 0 is bottom of page. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotURI

```java
public final boolean AddAnnotURI(
    float[] rect,
    String uri
)
```

add URL link to page. 

**Parameters**: 

  * **rect** link area rect [left, top, right, bottom] in PDF coordinate. 
  * **uri** url address, example: "http://www.radaee.com/en" 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotStamp

```java
public final boolean AddAnnotStamp(
    float[] rect,
    int icon
)
```

add an Rubber Stamp to page. 

**Parameters**: 

  * **rect** icon area rect [left, top, right, bottom] in PDF coordinate. 
  * **icon** predefined value as below:

 0: "Draft"(default icon)

 1: "Approved"

 2: "Experimental"

 3: "NotApproved"

 4: "AsIs"

 5: "Expired"

 6: "NotForPublicRelease"

 7: "Confidential"

 8: "Final"

 9: "Sold"

 10: "Departmental"

 11: "ForComment"

 12: "TopSecret"

 13: "ForPublicRelease"

 14: "Accepted"

 15: "Rejected"

 16: "Witness"

 17: "InitialHere"

 18: "SignHere"

 19: "Void"

 20: "Completed"

 21: "PreliminaryResults"

 22: "InformationOnly"

 23: "End"


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotInk

```java
public final boolean AddAnnotInk(
    Matrix mat,
    Ink ink,
    float orgx,
    float orgy
)
```

add hand-writing to page. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) for Render function. 
  * **ink** [Ink](com.radaee.pdf.Ink) object 
  * **orgx** origin x coordinate in page. in [DIB](com.radaee.pdf.DIB) coordinate system 
  * **orgy** origin y coordinate in page. in [DIB](com.radaee.pdf.DIB) coordinate system 


**Return**: true or false

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotHWriting

```java
public final boolean AddAnnotHWriting(
    Matrix mat,
    HWriting hwriting,
    float orgx,
    float orgy
)
```

add hand-writing to page. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) for Render function. 
  * **hwriting** hand writing object 
  * **orgx** origin x coordinate in page. in [DIB](com.radaee.pdf.DIB) coordinate system 
  * **orgy** origin y coordinate in page. in [DIB](com.radaee.pdf.DIB) coordinate system 


**Return**: true or false

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotGlyph

```java
public final boolean AddAnnotGlyph(
    Matrix mat,
    Path path,
    int color,
    boolean winding
)
```

add a user-defined glyph to page. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) for Render function. 
  * **path** [Path](com.radaee.pdf.Path) object. 
  * **color** text color, formated as 0xAARRGGBB. 
  * **winding** if true, using winding fill rule, otherwise using odd-even fill rule. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotRect

```java
public final boolean AddAnnotRect(
    Matrix mat,
    float[] rect,
    float width,
    int color,
    int fill_color
)
```

add rectangle to page. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) for Render function. 
  * **rect** 4 elements for left, top, right, bottom in [DIB](com.radaee.pdf.DIB) coordinate system 
  * **width** line width 
  * **color** rectangle color, formated as 0xAARRGGBB 
  * **fill_color** fill color in rectangle, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotLine

```java
public final boolean AddAnnotLine(
    Matrix mat,
    float[] pt1,
    float[] pt2,
    int style1,
    int style2,
    float width,
    int color,
    int fill_color
)
```

add line to page. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) for Render function. 
  * **pt1** start point, 2 elements for x,y 
  * **pt2** end point, 2 elements for x,y 
  * **style1** style for start point:

 0: None

 1: Arrow

 2: Closed Arrow

 3: Square

 4: Circle

 5: Butt

 6: Diamond

 7: Reverted Arrow

 8: Reverted Closed Arrow

 9: Slash 
  * **style2** style for end point, values are same as style1. 
  * **width** line width in [DIB](com.radaee.pdf.DIB) coordinate 
  * **color** line color. same as addAnnotRect. 
  * **fill_color** fill color. same as addAnnotRect. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotEllipse

```java
public final boolean AddAnnotEllipse(
    Matrix mat,
    float[] rect,
    float width,
    int color,
    int fill_color
)
```

add ellipse to page. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) for Render function. 
  * **rect** 4 elements for left, top, right, bottom in [DIB](com.radaee.pdf.DIB) coordinate system 
  * **width** line width 
  * **color** ellipse color, formated as 0xAARRGGBB 
  * **fill_color** fill color in ellipse, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 


**Return**: true or false

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotPopup

```java
public final boolean AddAnnotPopup(
    Annotation parent,
    float[] rect,
    boolean open
)
```


### function AddAnnotMarkup

```java
public boolean AddAnnotMarkup(
    Matrix mat,
    float[] rects,
    int type
)
```

add a text-markup annotation to page. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) for Render function. 
  * **rects** 4 * n rectangles, each 4 elements: left, top, right, bottom in [DIB](com.radaee.pdf.DIB) coordinate system. n is decided by length of array. 
  * **type** 0: Highlight, 1: Underline, 2: StrikeOut, 3: Highlight without round corner. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotInk

```java
public final boolean AddAnnotInk(
    Ink ink
)
```

add hand-writing to page. 

**Parameters**: 

  * **ink** [Ink](com.radaee.pdf.Ink) object in PDF coordinate. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotLine

```java
public final boolean AddAnnotLine(
    float[] pt1,
    float[] pt2,
    int style1,
    int style2,
    float width,
    int color,
    int icolor
)
```

add line to page. 

**Parameters**: 

  * **pt1** start point in PDF coordinate, 2 elements for x,y 
  * **pt2** end point in PDF coordinate, 2 elements for x,y 
  * **style1** style for start point:

 0: None

 1: Arrow

 2: Closed Arrow

 3: Square

 4: Circle

 5: Butt

 6: Diamond

 7: Reverted Arrow

 8: Reverted Closed Arrow

 9: Slash 
  * **style2** style for end point, values are same as style1. 
  * **width** line width in [DIB](com.radaee.pdf.DIB) coordinate 
  * **color** line color. same as addAnnotRect. 
  * **icolor** fill color, used to fill arrows of the line. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotRect

```java
public final boolean AddAnnotRect(
    float[] rect,
    float width,
    int color,
    int fill_color
)
```

add rectangle to page. 

**Parameters**: 

  * **rect** 4 elements for left, top, right, bottom in PDF coordinate system 
  * **width** line width in PDF coordinate. 
  * **color** rectangle color, formated as 0xAARRGGBB 
  * **fill_color** fill color in rectangle, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotEllipse

```java
public final boolean AddAnnotEllipse(
    float[] rect,
    float width,
    int color,
    int fill_color
)
```

add ellipse to page. 

**Parameters**: 

  * **rect** 4 elements for left, top, right, bottom in PDF coordinate system 
  * **width** line width in PDF coordinate 
  * **color** ellipse color, formated as 0xAARRGGBB 
  * **fill_color** fill color in ellipse, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 


**Return**: true or false

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotEditbox

```java
public final boolean AddAnnotEditbox(
    float[] rect,
    int line_clr,
    float line_w,
    int fill_clr,
    float tsize,
    int text_clr
)
```

add an edit-box on page. 

**Parameters**: 

  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 
  * **line_clr** color of border line, formated as 0xAARRGGBB. 
  * **line_w** width of border line. 
  * **fill_clr** color of background, formated as 0xAARRGGBB. AA must same to line_clr AA, or 0 means no fill color. 
  * **tsize** text size in PDF coordinate system. 
  * **text_clr** text color, formated as 0xAARRGGBB. AA must same to line_clr AA 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 the font of edit box is set by Global.setTextFont in [Global.Init()](com.radaee.pdf.Global#function-init).

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require premium license. 


### function AddAnnotPolygon

```java
public final boolean AddAnnotPolygon(
    Path path,
    int color,
    int fill_color,
    float width
)
```

add polygon to page. 

**Parameters**: 

  * **path** must be a closed contour. 
  * **color** stroke color formated as 0xAARRGGBB. 
  * **fill_color** fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 
  * **width** stroke width in PDF coordinate 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotPolyline

```java
public final boolean AddAnnotPolyline(
    Path path,
    int style1,
    int style2,
    int color,
    int fill_color,
    float width
)
```

add polyline to page. 

**Parameters**: 

  * **path** must be a set of unclosed lines. do not container any move-to operation except the first point in the path. 
  * **style1** style for start point:

 0: None

 1: Arrow

 2: Closed Arrow

 3: Square

 4: Circle

 5: Butt

 6: Diamond

 7: Reverted Arrow

 8: Reverted Closed Arrow

 9: Slash 
  * **style2** style for end point, values are same as style1. 
  * **color** stroke color formated as 0xAARRGGBB. 
  * **fill_color** fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 
  * **width** stroke width in PDF coordinate 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotMarkup

```java
public boolean AddAnnotMarkup(
    int cindex1,
    int cindex2,
    int type
)
```

add a text-markup annotation to page. 

**Parameters**: 

  * **cindex1** first char index 
  * **cindex2** second char index 
  * **type** type as following:

 0: Highlight

 1: Underline

 2: StrikeOut

 3: Highlight without round corner

 4: Squiggly underline. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be only invoked after ObjsStart.

 this method require professional or premium license 


### function AddAnnotBitmap

```java
public final boolean AddAnnotBitmap(
    DocImage image,
    float[] rect
)
```

add a bitmap object as an annotation to page. 

**Parameters**: 

  * **image** [DocImage](com.radaee.pdf.Document.DocImage) object return from [Document.NewImage](com.radaee.pdf.Document#function-newimage)*(); 
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license, and [Document.SetCache()](com.radaee.pdf.Document#function-setcache) invoked. 


### function AddAnnotAttachment

```java
public final boolean AddAnnotAttachment(
    String path,
    int icon,
    float[] rect
)
```

add a file as an attachment to page. 

**Parameters**: 

  * **path** absolute path name to the file. 
  * **icon** icon display to the page. values as:

 0: PushPin

 1: Graph

 2: Paperclip

 3: Tag
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license, and [Document.SetCache](com.radaee.pdf.Document#function-setcache) invoked. 


### function AddAnnotRichMedia

```java
public final boolean AddAnnotRichMedia(
    String path_player,
    String path_content,
    int type,
    DocImage image,
    float[] rect
)
```

add a RichMedia annotation to page. 

**Parameters**: 

  * **path_player** path-name to flash player. example: "/sdcard/VideoPlayer.swf", "/sdcard/AudioPlayer.swf" 
  * **path_content** path-name to RichMedia content. example: "/sdcard/video.mp4", "/sdcard/audio.mp3" 
  * **type** 0: Video, 1: Audio, 2: Flash, 3: 3D

 Video like *.mpg, *.mp4 ...

 Audio like *.mp3 ...
  * **image** [DocImage](com.radaee.pdf.Document.DocImage) object return from [Document.NewImage](com.radaee.pdf.Document#function-newimage)*(); 
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 


**Return**: true or false. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license, and [Document.SetCache](com.radaee.pdf.Document#function-setcache) invoked. 


### function AddAnnotText

```java
public final boolean AddAnnotText(
    float[] pt
)
```

add a sticky text annotation to page. 

**Parameters**: 

  * **pt** 2 elements: x, y in PDF coordinate system. 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotEditbox

```java
public final boolean AddAnnotEditbox(
    Matrix mat,
    float[] rect,
    int line_clr,
    float line_w,
    int fill_clr,
    int text_clr,
    float tsize
)
```

add an edit-box on page. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) object that passed to Render or RenderToBmp function. 
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 
  * **line_clr** color of border line, formated as 0xAARRGGBB. 
  * **line_w** width of border line. 
  * **fill_clr** color of background, formated as 0xAARRGGBB. AA must same to line_clr AA, or 0 means no fill color. 
  * **tsize** text size in [DIB](com.radaee.pdf.DIB) coordinate system. 
  * **text_clr** text color, formated as 0xAARRGGBB. AA must same to line_clr AA 


**Return**: true or false.

 the added annotation can be obtained by [Page.GetAnnot](com.radaee.pdf.Page#function-getannot)([Page.GetAnnotCount()](com.radaee.pdf.Page#function-getannotcount) - 1), if this method return true. 



 the font of edit box is set by Global.setTextFont in [Global.Init()](com.radaee.pdf.Global#function-init).

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require premium license. 


### function ReflowStart

```java
public final float ReflowStart(
    float width,
    float scale,
    boolean enable_images
)
```

Start Reflow. 

**Parameters**: 

  * **width** input width, function calculate height. 
  * **scale** scale base to 72 DPI, 2.0 means 144 DPI. the reflowed text will displayed in scale 
  * **enable_images** enable reflow images. 


**Return**: the height that reflow needed. 



 this method require professional or premium license 


### function Reflow

```java
public final boolean Reflow(
    DIB dib,
    float orgx,
    float orgy
)
```

Reflow to dib. 

**Parameters**: 

  * **dib** dib to render 
  * **orgx** origin x coordinate 
  * **orgy** origin y coordinate 


**Return**: true or false 



 this method require professional or premium license 


### function ReflowToBmp

```java
public final boolean ReflowToBmp(
    Bitmap bitmap,
    float orgx,
    float orgy
)
```

Reflow to Bitmap object. 

**Parameters**: 

  * **bitmap** bitmap to reflow 
  * **orgx** origin x coordinate 
  * **orgy** origin y coordinate 


**Return**: true or false 



 this method require professional or premium license 


### function ReflowGetParaCount

```java
public final int ReflowGetParaCount()
```

get reflow paragraph count. 

**Return**: count 



 this method require professional or premium license 


### function ReflowGetCharCount

```java
public final int ReflowGetCharCount(
    int iparagraph
)
```

get one paragraph's char count. 

**Parameters**: 

  * **iparagraph** paragraph index range[0, [ReflowGetParaCount()](com.radaee.pdf.Page#function-reflowgetparacount)-1] 


**Return**: char count 



 this method require professional or premium license 


### function ReflowGetCharWidth

```java
public final float ReflowGetCharWidth(
    int iparagraph,
    int ichar
)
```

get char's font width. 

**Parameters**: 

  * **iparagraph** paragraph index range[0, [ReflowGetParaCount()](com.radaee.pdf.Page#function-reflowgetparacount)-1] 
  * **ichar** char index range[0, [ReflowGetCharCount()](com.radaee.pdf.Page#function-reflowgetcharcount)] 


**Return**: font width for this char 



 this method require professional or premium license 


### function ReflowGetCharHeight

```java
public final float ReflowGetCharHeight(
    int iparagraph,
    int ichar
)
```

get char's font height. 

**Parameters**: 

  * **iparagraph** paragraph index range[0, [ReflowGetParaCount()](com.radaee.pdf.Page#function-reflowgetparacount)-1] 
  * **ichar** char index range[0, [ReflowGetCharCount()](com.radaee.pdf.Page#function-reflowgetcharcount)] 


**Return**: font height for this char 



 this method require professional or premium license 


### function ReflowGetCharColor

```java
public final int ReflowGetCharColor(
    int iparagraph,
    int ichar
)
```

get char's fill color for display. 

**Parameters**: 

  * **iparagraph** paragraph index range[0, [ReflowGetParaCount()](com.radaee.pdf.Page#function-reflowgetparacount)-1] 
  * **ichar** char index range[0, [ReflowGetCharCount()](com.radaee.pdf.Page#function-reflowgetcharcount)] 


**Return**: color value formatted 0xAARRGGBB, AA: alpha value, RR:red, GG:green, BB:blue 



 this method require professional or premium license 


### function ReflowGetCharUnicode

```java
public final int ReflowGetCharUnicode(
    int iparagraph,
    int ichar
)
```

get char's unicode value. 

**Parameters**: 

  * **iparagraph** paragraph index range[0, [ReflowGetParaCount()](com.radaee.pdf.Page#function-reflowgetparacount)-1] 
  * **ichar** char index range[0, [ReflowGetCharCount()](com.radaee.pdf.Page#function-reflowgetcharcount)] 


**Return**: unicode 



 this method require professional or premium license 


### function ReflowGetCharFont

```java
public final String ReflowGetCharFont(
    int iparagraph,
    int ichar
)
```

get char's font name. 

**Parameters**: 

  * **iparagraph** paragraph index range[0, [ReflowGetParaCount()](com.radaee.pdf.Page#function-reflowgetparacount)-1] 
  * **ichar** char index range[0, [ReflowGetCharCount()](com.radaee.pdf.Page#function-reflowgetcharcount)] 


**Return**: name string 



 this method require professional or premium license 


### function ReflowGetCharRect

```java
public final void ReflowGetCharRect(
    int iparagraph,
    int ichar,
    int orgx,
    int orgy,
    float[] rect
)
```

get char's bound box. 

**Parameters**: 

  * **iparagraph** paragraph index range[0, [ReflowGetParaCount()](com.radaee.pdf.Page#function-reflowgetparacount)-1] 
  * **ichar** char index range[0, [ReflowGetCharCount()](com.radaee.pdf.Page#function-reflowgetcharcount)] 
  * **rect** output: 4 element as [left, top, right, bottom]. 




 this method require professional or premium license 


### function ReflowGetText

```java
public String ReflowGetText(
    int iparagraph1,
    int ichar1,
    int iparagraph2,
    int ichar2
)
```

get text from range. 

**Parameters**: 

  * **iparagraph1** first position 
  * **ichar1** first position 
  * **iparagraph2** second position 
  * **ichar2** second position 


**Return**: string value or null 



 this method require professional or premium license 


### function AddResFont

```java
public ResFont AddResFont(
    DocFont font
)
```

add a font as resource of this page. 

**Parameters**: 

  * **font** font object created by [Document.NewFontCID()](com.radaee.pdf.Document#function-newfontcid)


**Return**: [ResFont](com.radaee.pdf.ResFont) or null. 



 a premium license is required for this method. 


### function AddResImage

```java
public ResImage AddResImage(
    DocImage image
)
```

add an image as resource of this page. 

**Parameters**: 

  * **image** image object created by [Document.NewImage()](com.radaee.pdf.Document#function-newimage) or [Document.NewImageJPEG()](com.radaee.pdf.Document#function-newimagejpeg)


**Return**: null means failed. 



 a premium license is required for this method. 


### function AddResGState

```java
public ResGState AddResGState(
    DocGState gstate
)
```

add GraphicState as resource of this page. 

**Parameters**: 

  * **gstate** ExtGraphicState created by [Document.NewGState()](com.radaee.pdf.Document#function-newgstate); 


**Return**: null means failed. 



 a premium license is required for this method. 


### function AddResForm

```java
public ResForm AddResForm(
    DocForm form
)
```

add Form as resource of this page. 

**Parameters**: 

  * **form** Form created by [Document.NewForm()](com.radaee.pdf.Document#function-newform); 


**Return**: null means failed. 



 a premium license is required for this method. 


### function AddContent

```java
public boolean AddContent(
    PageContent content,
    boolean flush
)
```

add content stream to this page. 

**Parameters**: 

  * **content** [PageContent](com.radaee.pdf.PageContent) object called PageContent.create(). 
  * **flush** does need flush all resources?

 true, if you want render page after this method, or false.

 if false, added texts won't displayed till [Document.Save()](com.radaee.pdf.Document#function-save) or [Document.SaveAs()](com.radaee.pdf.Document#function-saveas) invoked. 


**Return**: true or false. 



 a premium license is required for this method. 


### function CopyAnnot

```java
public boolean CopyAnnot(
    Annotation annot,
    float[] rect
)
```

clone an annotation object to this page. 

**Parameters**: 

  * **annot** [Annotation](com.radaee.pdf.Page.Annotation) object must be in this document.. 
  * **rect** [left, top, right, bottom] in PDF coordinate. 


**Return**: true or false. 



 this method need a professional or premium license. 


### function FlatAnnots

```java
public boolean FlatAnnots()
```

remove all annotations and display it as normal content on page. 

**Return**: true or false 



 this method require premium license. 


### function ImportAnnot

```java
public boolean ImportAnnot(
    float[] rect,
    byte[] data
)
```

import annotation from memory(byte array)   a premium license is required for this method. 

**Parameters**: 

  * **rect** [left, top, right, bottom] in PDF coordinate. which is the import annotation's position. 
  * **data** data returned from [Annotation.Export()](com.radaee.pdf.Page.Annotation#function-export)


**Return**: true or false. 

## Protected Functions Documentation

### function finalize

```java
protected void finalize()
```


## Protected Attributes Documentation

### variable hand

```java
long hand = 0;
```


### variable m_doc

```java
Document m_doc;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
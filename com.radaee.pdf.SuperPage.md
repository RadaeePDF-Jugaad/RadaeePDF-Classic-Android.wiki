---
title: com.radaee.pdf.SuperPage

---

# com.radaee.pdf.SuperPage





Inherits from [com.radaee.pdf.Page](com.radaee.pdf.Page)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SuperPage](com.radaee.pdf.SuperPage#function-superpage)**([Page](com.radaee.pdf.Page) page, [SuperDoc.DocInfo](com.radaee.pdf.SuperDoc.DocInfo) dinfo) |
| void | **[Close](com.radaee.pdf.SuperPage#function-close)**()<br>Close page object and free memory.  |

## Additional inherited members

**Public Classes inherited from [com.radaee.pdf.Page](com.radaee.pdf.Page)**

|                | Name           |
| -------------- | -------------- |
| class | **[Annotation](com.radaee.pdf.Page.Annotation)**  |
| class | **[Finder](com.radaee.pdf.Page.Finder)**  |

**Public Functions inherited from [com.radaee.pdf.Page](com.radaee.pdf.Page)**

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

**Protected Functions inherited from [com.radaee.pdf.Page](com.radaee.pdf.Page)**

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.pdf.Page#function-finalize)**() |

**Protected Attributes inherited from [com.radaee.pdf.Page](com.radaee.pdf.Page)**

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.Page#variable-hand)**  |
| [Document](com.radaee.pdf.Document) | **[m_doc](com.radaee.pdf.Page#variable-m-doc)**  |


## Public Functions Documentation

### function SuperPage

```java
public SuperPage(
    Page page,
    SuperDoc.DocInfo dinfo
)
```


### function Close

```java
public void Close()
```

Close page object and free memory. 

**Reimplements**: [com.radaee.pdf.Page.Close](com.radaee.pdf.Page#function-close)


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
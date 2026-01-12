---
title: com.radaee.pdf.Page.Annotation

---

# com.radaee.pdf.Page.Annotation





## Public Functions

|                | Name           |
| -------------- | -------------- |
| final [Ref](com.radaee.pdf.adv.Ref) | **[Advance_GetRef](com.radaee.pdf.Page.Annotation#function-advance-getref)**()<br>advanced function to get reference of annotation object.  |
| final void | **[Advance_Reload](com.radaee.pdf.Page.Annotation#function-advance-reload)**()<br>advanced function to reload annotation object, after advanced methods update annotation object data.  |
| final long | **[GetRef](com.radaee.pdf.Page.Annotation#function-getref)**() |
| int | **[GetIndexInPage](com.radaee.pdf.Page.Annotation#function-getindexinpage)**()<br>get this annotation index in page.  |
| final boolean | **[MoveToPage](com.radaee.pdf.Page.Annotation#function-movetopage)**([Page](com.radaee.pdf.Page) dst_page, float[] rect)<br>move annotation to another page.  |
| final boolean | **[RenderToBmp](com.radaee.pdf.Page.Annotation#function-rendertobmp)**(Bitmap bitmap)<br>render an annotation to Bitmap.  |
| final int | **[GetFieldType](com.radaee.pdf.Page.Annotation#function-getfieldtype)**()<br>get annotation field type in acroForm.  |
| final int | **[GetFieldFlag](com.radaee.pdf.Page.Annotation#function-getfieldflag)**()<br>get annotation field flag in acroForm.  |
| final String | **[GetFieldName](com.radaee.pdf.Page.Annotation#function-getfieldname)**()<br>get name of the annotation without NO.  |
| final String | **[GetFieldNameWithNO](com.radaee.pdf.Page.Annotation#function-getfieldnamewithno)**()<br>get name of the annotation.  |
| final String | **[GetFieldFullName](com.radaee.pdf.Page.Annotation#function-getfieldfullname)**()<br>get name of the annotation.  |
| final String | **[GetFieldFullName2](com.radaee.pdf.Page.Annotation#function-getfieldfullname2)**()<br>get full name of the annotation with more details.  |
| final int | **[GetType](com.radaee.pdf.Page.Annotation#function-gettype)**()<br>get annotation type.  |
| final String | **[GetModifyDate](com.radaee.pdf.Page.Annotation#function-getmodifydate)**()<br>get modify DateTime of [Annotation](com.radaee.pdf.Page.Annotation).  |
| final boolean | **[SetModifyDate](com.radaee.pdf.Page.Annotation#function-setmodifydate)**(String mdt)<br>set modify DateTime of [Annotation](com.radaee.pdf.Page.Annotation).  |
| final boolean | **[IsLocked](com.radaee.pdf.Page.Annotation#function-islocked)**()<br>check if position and size of the annotation is locked?   this method require professional or premium license  |
| final void | **[SetLocked](com.radaee.pdf.Page.Annotation#function-setlocked)**(boolean lock)<br>set annotation lock status.  |
| final boolean | **[IsLockedContent](com.radaee.pdf.Page.Annotation#function-islockedcontent)**()<br>check if texts of the annotation is locked?   this method require professional or premium license  |
| final boolean | **[IsHide](com.radaee.pdf.Page.Annotation#function-ishide)**()<br>check whether the annotation is hide.  |
| final float[] | **[GetRect](com.radaee.pdf.Page.Annotation#function-getrect)**()<br>get annotation's box rectangle.  |
| final void | **[SetRect](com.radaee.pdf.Page.Annotation#function-setrect)**(float left, float top, float right, float bottom)<br>set annotation's box rectangle.  |
| final float[] | **[GetMarkupRects](com.radaee.pdf.Page.Annotation#function-getmarkuprects)**()<br>get markup annotation's boxes.  |
| final void | **[SetHide](com.radaee.pdf.Page.Annotation#function-sethide)**(boolean hide)<br>set hide status for annotation.  |
| final [Annotation](com.radaee.pdf.Page.Annotation#function-annotation) | **[GetPopup](com.radaee.pdf.Page.Annotation#function-getpopup)**()<br>get popup [Annotation](com.radaee.pdf.Page.Annotation) associate to this annotation.  |
| final boolean | **[GetPopupOpen](com.radaee.pdf.Page.Annotation#function-getpopupopen)**()<br>get open status for Popup [Annotation](com.radaee.pdf.Page.Annotation).  |
| final boolean | **[SetPopupOpen](com.radaee.pdf.Page.Annotation#function-setpopupopen)**(boolean open)<br>set open status for Popup [Annotation](com.radaee.pdf.Page.Annotation).  |
| int | **[GetReplyCount](com.radaee.pdf.Page.Annotation#function-getreplycount)**() |
| [Annotation](com.radaee.pdf.Page.Annotation#function-annotation) | **[GetReply](com.radaee.pdf.Page.Annotation#function-getreply)**(int idx) |
| final String | **[GetPopupText](com.radaee.pdf.Page.Annotation#function-getpopuptext)**()<br>get annotation's popup text.  |
| final boolean | **[SetPopupLabel](com.radaee.pdf.Page.Annotation#function-setpopuplabel)**(String val)<br>set annotation's popup label, mostly it means the author.  |
| final String | **[GetPopupLabel](com.radaee.pdf.Page.Annotation#function-getpopuplabel)**()<br>get annotation's popup text, mostly it means the author.  |
| boolean | **[SetPopupText](com.radaee.pdf.Page.Annotation#function-setpopuptext)**(String val)<br>set annotation's popup text.  |
| final String | **[GetPopupSubject](com.radaee.pdf.Page.Annotation#function-getpopupsubject)**()<br>get annotation's popup subject.  |
| final boolean | **[SetPopupSubject](com.radaee.pdf.Page.Annotation#function-setpopupsubject)**(String val)<br>set annotation's popup subject.  |
| final int | **[GetDest](com.radaee.pdf.Page.Annotation#function-getdest)**()<br>get annotation's destination.  |
| final String | **[GetRemoteDest](com.radaee.pdf.Page.Annotation#function-getremotedest)**()<br>get remote link.  |
| final String | **[GetName](com.radaee.pdf.Page.Annotation#function-getname)**()<br>get annotation's name("NM" entry).  |
| final boolean | **[SetName](com.radaee.pdf.Page.Annotation#function-setname)**(String name)<br>set annotation's name("NM" entry).  |
| final String | **[GetURI](com.radaee.pdf.Page.Annotation#function-geturi)**()<br>get annotation's URL link string.  |
| final String | **[GetJS](com.radaee.pdf.Page.Annotation#function-getjs)**()<br>get annotation's java-script string.  |
| final String | **[GetAdditionalJS](com.radaee.pdf.Page.Annotation#function-getadditionaljs)**(int idx)<br>get additional action, for java script.  |
| final String | **[GetFileLink](com.radaee.pdf.Page.Annotation#function-getfilelink)**()<br>get annotation's file link path string.  |
| final String | **[Get3D](com.radaee.pdf.Page.Annotation#function-get3d)**()<br>get annotation's 3D object name.  |
| final String | **[GetMovie](com.radaee.pdf.Page.Annotation#function-getmovie)**()<br>get annotation's movie name.  |
| final String | **[GetSound](com.radaee.pdf.Page.Annotation#function-getsound)**()<br>get annotation's sound name.  |
| final String | **[GetAttachment](com.radaee.pdf.Page.Annotation#function-getattachment)**()<br>get annotation's attachment name.  |
| final String | **[GetRendition](com.radaee.pdf.Page.Annotation#function-getrendition)**() |
| final boolean | **[Get3DData](com.radaee.pdf.Page.Annotation#function-get3ddata)**(String save_file)<br>get annotation's 3D data.  |
| final boolean | **[GetMovieData](com.radaee.pdf.Page.Annotation#function-getmoviedata)**(String save_file)<br>get annotation's movie data.  |
| final boolean | **[GetSoundData](com.radaee.pdf.Page.Annotation#function-getsounddata)**(int[] paras, String save_file)<br>get annotation's sound data.  |
| final boolean | **[GetAttachmentData](com.radaee.pdf.Page.Annotation#function-getattachmentdata)**(String save_file)<br>get annotation's attachment data.  |
| final boolean | **[GetRenditionData](com.radaee.pdf.Page.Annotation#function-getrenditiondata)**(String save_file) |
| final int | **[GetRichMediaItemCount](com.radaee.pdf.Page.Annotation#function-getrichmediaitemcount)**()<br>get item count of RichMedia annotation.  |
| final int | **[GetRichMediaItemActived](com.radaee.pdf.Page.Annotation#function-getrichmediaitemactived)**()<br>get actived item of RichMedia annotation.  |
| final int | **[GetRichMediaItemType](com.radaee.pdf.Page.Annotation#function-getrichmediaitemtype)**(int idx)<br>get content type of an item of RichMedia annotation.  |
| final String | **[GetRichMediaItemAsset](com.radaee.pdf.Page.Annotation#function-getrichmediaitemasset)**(int idx)<br>return asset name of content of an item of RichMedia annotation.  |
| final String | **[GetRichMediaItemPara](com.radaee.pdf.Page.Annotation#function-getrichmediaitempara)**(int idx)<br>return parameters of an item of RichMedia annotation.  |
| final String | **[GetRichMediaItemSource](com.radaee.pdf.Page.Annotation#function-getrichmediaitemsource)**(int idx)<br>return source of an item of RichMedia annotation.  |
| final boolean | **[GetRichMediaItemSourceData](com.radaee.pdf.Page.Annotation#function-getrichmediaitemsourcedata)**(int idx, String save_path)<br>save source of an item of RichMedia annotation to a file.  |
| final boolean | **[GetRichMediaData](com.radaee.pdf.Page.Annotation#function-getrichmediadata)**(String asset, String save_path)<br>save an asset to a file.  |
| final int | **[GetEditType](com.radaee.pdf.Page.Annotation#function-getedittype)**()<br>get type of edit-box.  |
| final int | **[GetEditMaxlen](com.radaee.pdf.Page.Annotation#function-geteditmaxlen)**()<br>get max-len of edit-box.  |
| final boolean | **[GetEditTextRect](com.radaee.pdf.Page.Annotation#function-getedittextrect)**(float[] rect)<br>get position and size of edit-box.  |
| final float | **[GetEditTextSize](com.radaee.pdf.Page.Annotation#function-getedittextsize)**()<br>get text size of edit-box and edit field.  |
| final boolean | **[SetEditTextSize](com.radaee.pdf.Page.Annotation#function-setedittextsize)**(float fsize)<br>et text size of edit-box and edit field.  |
| final int | **[GetEditTextAlign](com.radaee.pdf.Page.Annotation#function-getedittextalign)**()<br>get text align of edit-box and edit field.  |
| final boolean | **[SetEditTextAlign](com.radaee.pdf.Page.Annotation#function-setedittextalign)**(int align)<br>set text align of edit-box and edit field.  |
| final String | **[GetFieldJS](com.radaee.pdf.Page.Annotation#function-getfieldjs)**(int idx)<br>get jsvascript action of fields.  |
| final String | **[GetFieldFormat](com.radaee.pdf.Page.Annotation#function-getfieldformat)**()<br>get format of field.  |
| final int | **[GetEditTextColor](com.radaee.pdf.Page.Annotation#function-getedittextcolor)**()<br>get text color for edit-box annotation.include text field and free-text.  |
| final boolean | **[SetEditTextColor](com.radaee.pdf.Page.Annotation#function-setedittextcolor)**(int color)<br>set text color for edit-box annotation.include text field and free-text   this method require premium license  |
| final String | **[GetEditText](com.radaee.pdf.Page.Annotation#function-getedittext)**()<br>get contents of edit-box.  |
| final boolean | **[SetEditText](com.radaee.pdf.Page.Annotation#function-setedittext)**(String text)<br>set value of edit-box.  |
| final boolean | **[SetEditText](com.radaee.pdf.Page.Annotation#function-setedittext)**(String value, String formatted)<br>set value and appearance of edit-box.  |
| final boolean | **[SetEditFont](com.radaee.pdf.Page.Annotation#function-seteditfont)**([DocFont](com.radaee.pdf.Document.DocFont) font)<br>set font of edittext.  |
| final int | **[GetComboItemCount](com.radaee.pdf.Page.Annotation#function-getcomboitemcount)**()<br>get item count of combo-box.  |
| final String | **[GetComboItem](com.radaee.pdf.Page.Annotation#function-getcomboitem)**(int item)<br>get an item of combo-box.  |
| final String | **[GetComboItemVal](com.radaee.pdf.Page.Annotation#function-getcomboitemval)**(int item)<br>get export value of combo-box.  |
| final int | **[GetComboItemSel](com.radaee.pdf.Page.Annotation#function-getcomboitemsel)**()<br>get current selected item index of combo-box.  |
| final boolean | **[SetComboItem](com.radaee.pdf.Page.Annotation#function-setcomboitem)**(int item)<br>set current selected.  |
| final boolean | **[IsListMultiSel](com.radaee.pdf.Page.Annotation#function-islistmultisel)**()<br>can list select more than 1 item?  |
| final int | **[GetListItemCount](com.radaee.pdf.Page.Annotation#function-getlistitemcount)**()<br>get item count of list-box.  |
| final String | **[GetListItem](com.radaee.pdf.Page.Annotation#function-getlistitem)**(int item)<br>get an item of list-box.  |
| final String | **[GetListItemVal](com.radaee.pdf.Page.Annotation#function-getlistitemval)**(int item)<br>get export value of list-box item.  |
| final boolean | **[RemoveListItem](com.radaee.pdf.Page.Annotation#function-removelistitem)**(int item)<br>only works under premium license.  |
| final boolean | **[InsertListItem](com.radaee.pdf.Page.Annotation#function-insertlistitem)**(int item, String val, String txt)<br>only works under premium license.  |
| final boolean | **[RemoveComboItem](com.radaee.pdf.Page.Annotation#function-removecomboitem)**(int item)<br>only works under premium license.  |
| final boolean | **[InsertComboItem](com.radaee.pdf.Page.Annotation#function-insertcomboitem)**(int item, String val, String txt)<br>only works under premium license.  |
| final boolean | **[IsReadOnly](com.radaee.pdf.Page.Annotation#function-isreadonly)**()<br>is this annotation read-only?  |
| final void | **[SetReadOnly](com.radaee.pdf.Page.Annotation#function-setreadonly)**(boolean read_only)<br>if annotation is field, then set field property   otherwise, set annotation property.  |
| final int[] | **[GetListSels](com.radaee.pdf.Page.Annotation#function-getlistsels)**()<br>get selected indexes of list-box.  |
| final boolean | **[SetListSels](com.radaee.pdf.Page.Annotation#function-setlistsels)**(int[] items)<br>set selects of list-box this method require premium license  |
| final int | **[GetCheckStatus](com.radaee.pdf.Page.Annotation#function-getcheckstatus)**()<br>get status of check-box and radio-box.  |
| final String | **[GetCheckValue](com.radaee.pdf.Page.Annotation#function-getcheckvalue)**()<br>get export value of check-box or radio-box this method require premium license  |
| final boolean | **[SetCheckValue](com.radaee.pdf.Page.Annotation#function-setcheckvalue)**(boolean check)<br>set value to check-box.  |
| final boolean | **[SetRadio](com.radaee.pdf.Page.Annotation#function-setradio)**()<br>check the radio-box and deselect others in radio group.  |
| final int | **[GetSignStatus](com.radaee.pdf.Page.Annotation#function-getsignstatus)**()<br>get status of signature field.  |
| final [Sign](com.radaee.pdf.Page#function-sign) | **[GetSign](com.radaee.pdf.Page.Annotation#function-getsign)**() |
| final boolean | **[GetReset](com.radaee.pdf.Page.Annotation#function-getreset)**()<br>check if the annotation is reset button?   this method require premium license  |
| final boolean | **[SetReset](com.radaee.pdf.Page.Annotation#function-setreset)**()<br>perform the button and reset the form.  |
| final String | **[GetSubmitTarget](com.radaee.pdf.Page.Annotation#function-getsubmittarget)**()<br>get annotation submit target.  |
| final String | **[GetSubmitPara](com.radaee.pdf.Page.Annotation#function-getsubmitpara)**()<br>get annotation submit parameters.  |
| final int | **[GetFillColor](com.radaee.pdf.Page.Annotation#function-getfillcolor)**()<br>get fill color of square/circle/highlight/line/ploygon/polyline/sticky text/free text/text field annotation.  |
| final boolean | **[SetFillColor](com.radaee.pdf.Page.Annotation#function-setfillcolor)**(int color)<br>set fill color of square/circle/highlight/line/ploygon/polyline/sticky text/free text/text field annotation.  |
| final int | **[GetStrokeColor](com.radaee.pdf.Page.Annotation#function-getstrokecolor)**()<br>get stroke color of square/circle/ink/line/underline/Squiggly/strikeout/ploygon/polyline/free text/text field annotation.  |
| final boolean | **[SetStrokeColor](com.radaee.pdf.Page.Annotation#function-setstrokecolor)**(int color)<br>set stroke color of square/circle/ink/line/underline/Squiggly/strikeout/ploygon/polyline/free text/text field annotation.  |
| final float | **[GetStrokeWidth](com.radaee.pdf.Page.Annotation#function-getstrokewidth)**()<br>get stroke width of square/circle/ink/line/ploygon/polyline/free text/text field annotation.  |
| final boolean | **[SetStrokeWidth](com.radaee.pdf.Page.Annotation#function-setstrokewidth)**(float width)<br>set stroke width of square/circle/ink/line/ploygon/polyline/free text/text field annotation.  |
| final boolean | **[SetStrokeDash](com.radaee.pdf.Page.Annotation#function-setstrokedash)**(float[] dash)<br>set stroke dash of square/circle/ink/line/ploygon/polyline/free text/text field annotation.  |
| final float[] | **[GetStrokeDash](com.radaee.pdf.Page.Annotation#function-getstrokedash)**() |
| final [Path](com.radaee.pdf.Path) | **[GetInkPath](com.radaee.pdf.Page.Annotation#function-getinkpath)**()<br>get [Path]() object from [Ink](com.radaee.pdf.Ink) annotation.  |
| final boolean | **[SetInkPath](com.radaee.pdf.Page.Annotation#function-setinkpath)**([Path](com.radaee.pdf.Path) path)<br>set [Path]() to [Ink](com.radaee.pdf.Ink) annotation.  |
| final [Path](com.radaee.pdf.Path) | **[GetPolygonPath](com.radaee.pdf.Page.Annotation#function-getpolygonpath)**()<br>get [Path]() object from Polygon annotation.  |
| final boolean | **[SetPolygonPath](com.radaee.pdf.Page.Annotation#function-setpolygonpath)**([Path](com.radaee.pdf.Path) path)<br>set [Path]() to Polygon annotation.  |
| final [Path](com.radaee.pdf.Path) | **[GetPolylinePath](com.radaee.pdf.Page.Annotation#function-getpolylinepath)**()<br>get [Path]() object from Polyline annotation.  |
| final boolean | **[SetPolylinePath](com.radaee.pdf.Page.Annotation#function-setpolylinepath)**([Path](com.radaee.pdf.Path) path)<br>set [Path]() to Polyline annotation.  |
| final float[] | **[GetLinePoint](com.radaee.pdf.Page.Annotation#function-getlinepoint)**(int idx)<br>get point of line annotation.  |
| final boolean | **[SetLinePoint](com.radaee.pdf.Page.Annotation#function-setlinepoint)**(float x1, float y1, float x2, float y2) |
| final int | **[GetLineStyle](com.radaee.pdf.Page.Annotation#function-getlinestyle)**()<br>get line style of line or polyline annotation.  |
| final boolean | **[SetLineStyle](com.radaee.pdf.Page.Annotation#function-setlinestyle)**(int style)<br>set line style of line or polyline annotation.  |
| final boolean | **[SetIcon](com.radaee.pdf.Page.Annotation#function-seticon)**(int icon)<br>set icon for sticky text note/file attachment/Rubber Stamp annotation.  |
| final boolean | **[SetIcon](com.radaee.pdf.Page.Annotation#function-seticon)**(String name, [DocForm](com.radaee.pdf.Document.DocForm) form)<br>set customized icon for: sticky text note/file attachment annotation, and unsigned signature field.  |
| final int | **[GetIcon](com.radaee.pdf.Page.Annotation#function-geticon)**()<br>get icon value for sticky text note/file attachment/Rubber Stamp annotation.  |
| final boolean | **[RemoveFromPage](com.radaee.pdf.Page.Annotation#function-removefrompage)**()<br>remove annotation   you should render page again to display modified data.  |
| final boolean | **[flateFromPage](com.radaee.pdf.Page.Annotation#function-flatefrompage)**()<br>flate single annotation   you should render page again to display modified data.  |
| final byte[] | **[Export](com.radaee.pdf.Page.Annotation#function-export)**()<br>export data from annotation.  |
| final int | **[SignField](com.radaee.pdf.Page.Annotation#function-signfield)**([DocForm](com.radaee.pdf.Document.DocForm) form, String cert_file, String pswd, String name, String reason, String location, String contact)<br>sign the empty field and save the PDF file.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[Annotation](com.radaee.pdf.Page.Annotation#function-annotation)**([Page](com.radaee.pdf.Page) annot_page, long annot_hand) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.Page.Annotation#variable-hand)**  |
| [Page](com.radaee.pdf.Page) | **[page](com.radaee.pdf.Page.Annotation#variable-page)**  |

## Public Functions Documentation

### function Advance_GetRef

```java
public final Ref Advance_GetRef()
```

advanced function to get reference of annotation object. 

**Return**: reference 



 this method require premium license. 


### function Advance_Reload

```java
public final void Advance_Reload()
```

advanced function to reload annotation object, after advanced methods update annotation object data. 



 this method require premium license. 


### function GetRef

```java
public final long GetRef()
```


### function GetIndexInPage

```java
public int GetIndexInPage()
```

get this annotation index in page. 

**Return**: 0 based index value or -1; 

### function MoveToPage

```java
public final boolean MoveToPage(
    Page dst_page,
    float[] rect
)
```

move annotation to another page. 

**Parameters**: 

  * **dst_page** page to move. 
  * **rect** [left, top, right, bottom] in PDF coordinate in dst_page. 


**Return**: true or false. 

<be> this method require professional or premium license.

 this method just like invoke [Page.CopyAnnot()](com.radaee.pdf.Page#function-copyannot) and [Annotation.RemoveFromPage()](com.radaee.pdf.Page.Annotation#function-removefrompage), but, less data generated.

 Notice: ObjsStart or RenderXXX shall be invoked for dst_page. 


### function RenderToBmp

```java
public final boolean RenderToBmp(
    Bitmap bitmap
)
```

render an annotation to Bitmap. 

**Parameters**: 

  * **bitmap** Bitmap object. 


**Return**: true or false. 

this method fully scale annotation to bitmap object.

 this method require professional or premium license.

 Notice 1: the render result may not correct for some annotation that not used Alpha Color blending.

 example: highlight annotation may not render correctly.

 Notice 2: you can invoke [Global.hideAnnots()](com.radaee.pdf.Global#function-hideannots) in [Global.Init()](com.radaee.pdf.Global#function-init), and invoke this method to handle Annotations by yourself. 


### function GetFieldType

```java
public final int GetFieldType()
```

get annotation field type in acroForm. 

**Return**: type as these values:

 0: unknown

 1: button field

 2: text field

 3: choice field

 4: signature field



 this method require premium license 


### function GetFieldFlag

```java
public final int GetFieldFlag()
```

get annotation field flag in acroForm. 

**Return**: flag&1 : read-only

 flag&2 : is required

 flag&4 : no export. 



 this method require premium license 


### function GetFieldName

```java
public final String GetFieldName()
```

get name of the annotation without NO. 

**Return**: null if it is not field, or name of the annotation, example: "EditBox1[0]". 

a fields group with same name "field#0","field#1"，got to "field".

 this method require premium license 


### function GetFieldNameWithNO

```java
public final String GetFieldNameWithNO()
```

get name of the annotation. 

**Return**: null if it is not field, or name of the annotation, example: "EditBox1[0]". 



 this method require premium license 


### function GetFieldFullName

```java
public final String GetFieldFullName()
```

get name of the annotation. 

**Return**: null if it is not field, or full name of the annotation, example: "Form1.EditBox1". 



 this method require premium license 


### function GetFieldFullName2

```java
public final String GetFieldFullName2()
```

get full name of the annotation with more details. 

**Return**: null if it is not field, or full name of the annotation, example: "Form1[0].EditBox1[0]". 



 this method require premium license 


### function GetType

```java
public final int GetType()
```

get annotation type. 

**Return**: type as these values:

 0: unknown

 1: text

 2: link

 3: free text

 4: line

 5: square

 6: circle

 7: polygon

 8: polyline

 9: text hilight

 10: text under line

 11: text squiggly

 12: text strikeout

 13: stamp

 14: caret

 15: ink

 16: popup

 17: file attachment

 18: sound

 19: movie

 20: widget

 21: screen

 22: print mark

 23: trap net

 24: water mark

 25: 3d object

 26: rich media 



 this method require professional or premium license 


### function GetModifyDate

```java
public final String GetModifyDate()
```

get modify DateTime of [Annotation](com.radaee.pdf.Page.Annotation). 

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



 this method require professional or premium license 


### function SetModifyDate

```java
public final boolean SetModifyDate(
    String mdt
)
```

set modify DateTime of [Annotation](com.radaee.pdf.Page.Annotation). 

**Parameters**: 

  * **mdt** the format descript in [GetModifyDate()](com.radaee.pdf.Page.Annotation#function-getmodifydate) or PDF-Reference-1.7 section 3.8.3 


**Return**: true or false. 



 this method require professional or premium license. 


### function IsLocked

```java
public final boolean IsLocked()
```

check if position and size of the annotation is locked?   this method require professional or premium license 

**Return**: true if locked, or not locked. 

### function SetLocked

```java
public final void SetLocked(
    boolean lock
)
```

set annotation lock status. 

**Parameters**: 

  * **lock** true if lock, otherwise false. 


### function IsLockedContent

```java
public final boolean IsLockedContent()
```

check if texts of the annotation is locked?   this method require professional or premium license 

**Return**: true if locked, or not locked. 

### function IsHide

```java
public final boolean IsHide()
```

check whether the annotation is hide. 

**Return**: true or false. 

### function GetRect

```java
public final float[] GetRect()
```

get annotation's box rectangle. 

**Return**: 4 elements: left, top, right, bottom in PDF coordinate system 



 this method require professional or premium license 


### function SetRect

```java
public final void SetRect(
    float left,
    float top,
    float right,
    float bottom
)
```

set annotation's box rectangle. 



 this method require professional or premium license.

 you shall render page after this invoked, to resize or move annotation. 


### function GetMarkupRects

```java
public final float[] GetMarkupRects()
```

get markup annotation's boxes. 

**Return**: float array, container many boxes.

 each 4 elements defined a box, as [left, top, right, bottom] in PDF coordinate.

 length of this array must be 4 times. 



 this method require professional or premium license 


### function SetHide

```java
public final void SetHide(
    boolean hide
)
```

set hide status for annotation. 

**Parameters**: 

  * **hide** true or false. 


this method require professional or premium license.

 you shall render page after this invoked, to hide annotation. 


### function GetPopup

```java
public final Annotation GetPopup()
```

get popup [Annotation](com.radaee.pdf.Page.Annotation) associate to this annotation. 

**Return**: Popup [Annotation](com.radaee.pdf.Page.Annotation), or null, if this annotation is Popup [Annotation](com.radaee.pdf.Page.Annotation), then return same as this. 

### function GetPopupOpen

```java
public final boolean GetPopupOpen()
```

get open status for Popup [Annotation](com.radaee.pdf.Page.Annotation). 

**Return**: true or false. 



 if this annotation is not popup annotation, it return Popup annotation open status, which associate to this annotation.

 this method require professional or premium license. 


### function SetPopupOpen

```java
public final boolean SetPopupOpen(
    boolean open
)
```

set open status for Popup [Annotation](com.radaee.pdf.Page.Annotation). 

**Return**: true or false. 



 if this annotation is not popup annotation, it set Popup annotation open status, which associate to this annotation.

 this method require professional or premium license. 


### function GetReplyCount

```java
public int GetReplyCount()
```


### function GetReply

```java
public Annotation GetReply(
    int idx
)
```


### function GetPopupText

```java
public final String GetPopupText()
```

get annotation's popup text. 

**Return**: text string or null if failed. 



 if this annotation is popup annotation, it get parent annotation's text.

 this method require professional or premium license. 


### function SetPopupLabel

```java
public final boolean SetPopupLabel(
    String val
)
```

set annotation's popup label, mostly it means the author. 

**Parameters**: 

  * **val** text string 


**Return**: true or false 



 if this annotation is popup annotation, it set parent annotation's text.

 this method require professional or premium license 


### function GetPopupLabel

```java
public final String GetPopupLabel()
```

get annotation's popup text, mostly it means the author. 

**Return**: text string or null if failed. 



 if this annotation is popup annotation, it get parent annotation's label.

 this method require professional or premium license. 


### function SetPopupText

```java
public boolean SetPopupText(
    String val
)
```

set annotation's popup text. 

**Parameters**: 

  * **val** text string 


**Return**: true or false 



 if this annotation is popup annotation, it set parent annotation's label.

 this method require professional or premium license 


### function GetPopupSubject

```java
public final String GetPopupSubject()
```

get annotation's popup subject. 

**Return**: subject string or null if failed. 



 if this annotation is popup annotation, it get parent annotation's subject.

 this method require professional or premium license 


### function SetPopupSubject

```java
public final boolean SetPopupSubject(
    String val
)
```

set annotation's popup subject. 

**Parameters**: 

  * **val** subject string 


**Return**: true or false 



 if this annotation is popup annotation, it set parent annotation's subject.

 this method require professional or premium license 


### function GetDest

```java
public final int GetDest()
```

get annotation's destination. 

**Return**: 0 based page NO, or -1 if failed. 



 this method require professional or premium license 


### function GetRemoteDest

```java
public final String GetRemoteDest()
```

get remote link. 

**Return**: a string format as "path/pageno", example "test.pdf/3", which pageno is 0 based page NO. 



 this method require professional or premium license 


### function GetName

```java
public final String GetName()
```

get annotation's name("NM" entry). 

**Return**: name string. 



 this method require professional or premium license 


### function SetName

```java
public final boolean SetName(
    String name
)
```

set annotation's name("NM" entry). 

**Parameters**: 

  * **name** name string to be set. 


**Return**: true or false. 



 this method require professional or premium license 


### function GetURI

```java
public final String GetURI()
```

get annotation's URL link string. 

**Return**: string of URL, or null 



 this method require professional or premium license 


### function GetJS

```java
public final String GetJS()
```

get annotation's java-script string. 

**Return**: string of java-script, or null. 



 this method require professional or premium license 


### function GetAdditionalJS

```java
public final String GetAdditionalJS(
    int idx
)
```

get additional action, for java script. 

**Parameters**: 

  * **idx** ievent type as below:

 0:(Optional; PDF 1.2) An action to be performed when the cursor enters the annotation’s active area.

 1:(Optional; PDF 1.2) An action to be performed when the cursor exits the annotation’s active area.

 2 (Optional; PDF 1.2) An action to be performed when the mouse button is pressed inside the annotation’s active area. (The name D stands for "down.")

 3:(Optional; PDF 1.2) An action to be performed when the mouse button is released inside the annotation’s active area. (The name U stands for "up.")

 4:(Optional; PDF 1.2; widget annotations only) An action to be performed when the annotation receives the input focus.

 5:(Optional; PDF 1.2; widget annotations only) (Uppercase B, lowercase L) An action to be performed when the annotation loses the input focus. (The name Bl stands for "blurred.")

 6:(Optional; PDF 1.5) An action to be performed when the page containing the annotation is opened (for example, when the user navigates to it from the next or previous page or by means of a link annotation or outline item). The action is executed after the O action in the page’s additional-actions dictionary (see Table 8.45) and the OpenAction entry in the document catalog (see Table 3.25), if such actions are present.

 7:(Optional; PDF 1.5) An action to be performed when the page containing the annotation is closed (for example, when the user navigates to the next or previous page, or follows a link annotation or outline item). The action is executed before the C action in the page’s additional-actions dictionary (see Table 8.45), if present.

 8:(Optional; PDF 1.5) An action to be performed when the page containing the annotation becomes visible in the viewer application’s user interface.

 9:(Optional; PDF 1.5) An action to be performed when the page containing the annotation is no longer visible in the viewer application’s user interface. 


**Return**: string of java-script, or null. 

### function GetFileLink

```java
public final String GetFileLink()
```

get annotation's file link path string. 

**Return**: string of link path, or null 



 this method require professional or premium license 


### function Get3D

```java
public final String Get3D()
```

get annotation's 3D object name. 

**Return**: name of the 3D object, or null 



 this method require professional or premium license 


### function GetMovie

```java
public final String GetMovie()
```

get annotation's movie name. 

**Return**: name of the movie, or null 



 this method require professional or premium license 


### function GetSound

```java
public final String GetSound()
```

get annotation's sound name. 

**Return**: name of the audio, or null 



 this method require professional or premium license 


### function GetAttachment

```java
public final String GetAttachment()
```

get annotation's attachment name. 

**Return**: name of the attachment, or null 



 this method require professional or premium license 


### function GetRendition

```java
public final String GetRendition()
```


### function Get3DData

```java
public final boolean Get3DData(
    String save_file
)
```

get annotation's 3D data. 

**Parameters**: 

  * **save_file** full path name to save data. 


**Return**: true if save_file created, or false. 

must be *.u3d format.

 this method require professional or premium license 


### function GetMovieData

```java
public final boolean GetMovieData(
    String save_file
)
```

get annotation's movie data. 

**Parameters**: 

  * **save_file** full path name to save data. 


**Return**: true if save_file created, or false. 



 this method require professional or premium license 


### function GetSoundData

```java
public final boolean GetSoundData(
    int[] paras,
    String save_file
)
```

get annotation's sound data. 

**Parameters**: 

  * **paras** paras[0] == 0, if formated audio file(*.mp3 ...). 
  * **save_file** full path name to save data. 


**Return**: true if save_file created, or false. 



 this method require professional or premium license 


### function GetAttachmentData

```java
public final boolean GetAttachmentData(
    String save_file
)
```

get annotation's attachment data. 

**Parameters**: 

  * **save_file** full path name to save data. 


**Return**: true if save_file created, or false. 



 this method require professional or premium license 


### function GetRenditionData

```java
public final boolean GetRenditionData(
    String save_file
)
```


### function GetRichMediaItemCount

```java
public final int GetRichMediaItemCount()
```

get item count of RichMedia annotation. 

**Return**: count of items, or -1 if not RichMedia annotation, and no premium license actived. 



 this method require professional or premium license. 


### function GetRichMediaItemActived

```java
public final int GetRichMediaItemActived()
```

get actived item of RichMedia annotation. 

**Return**: index of actived item, or -1 if not RichMedia annotation, and no premium license actived. 



 this method require professional or premium license. 


### function GetRichMediaItemType

```java
public final int GetRichMediaItemType(
    int idx
)
```

get content type of an item of RichMedia annotation. 

**Parameters**: 

  * **idx** range in [0, Annot.GetRichMediaItemCount()] 


**Return**: type of item:

 -1: unknown or error.

 0: Video.

 1：Sound.

 2:Flash file object.

 3:3D file object.



 this method require professional or premium license. 


### function GetRichMediaItemAsset

```java
public final String GetRichMediaItemAsset(
    int idx
)
```

return asset name of content of an item of RichMedia annotation. 

**Parameters**: 

  * **idx** range in [0, Annot.GetRichMediaItemCount()] 


**Return**: asset name, or null.

 asset name example: "VideoPlayer.swf" 



 this method require professional or premium license. 


### function GetRichMediaItemPara

```java
public final String GetRichMediaItemPara(
    int idx
)
```

return parameters of an item of RichMedia annotation. 

**Parameters**: 

  * **idx** range in [0, Annot.GetRichMediaItemCount()] 


**Return**: parameter string, or null.

 parameter example: "source=myvideo.mp4&skin=SkinOverAllNoFullNoCaption.swf&skinAutoHide=true&skinBackgroundColor=0x5F5F5F&skinBackgroundAlpha=0.75&volume=1.00" 



 this method require professional or premium license. 


### function GetRichMediaItemSource

```java
public final String GetRichMediaItemSource(
    int idx
)
```

return source of an item of RichMedia annotation. 

**Parameters**: 

  * **idx** range in [0, Annot.GetRichMediaItemCount()] 


**Return**: parameter string, or null.

 parameter example: "source=myvideo.mp4&skin=SkinOverAllNoFullNoCaption.swf&skinAutoHide=true&skinBackgroundColor=0x5F5F5F&skinBackgroundAlpha=0.75&volume=1.00"

 the source is "source=myvideo.mp4", return string is "myvideo.mp4" 



 this method require professional or premium license. 


### function GetRichMediaItemSourceData

```java
public final boolean GetRichMediaItemSourceData(
    int idx,
    String save_path
)
```

save source of an item of RichMedia annotation to a file. 

**Parameters**: 

  * **idx** range in [0, Annot.GetRichMediaItemCount()] 
  * **save_path** absolute path to save file, like "/sdcard/app_data/myvideo.mp4" 


**Return**: true or false. 



 this method require professional or premium license. 


### function GetRichMediaData

```java
public final boolean GetRichMediaData(
    String asset,
    String save_path
)
```

save an asset to a file. 

**Parameters**: 

  * **asset** asset name in RichMedia assets list. 
  * **save_path** absolute path to save file, like "/sdcard/app_data/myvideo.mp4" 


**Return**: true or false. example:

 GetRichMediaItemAsset(0) return player window named as "VideoPlayer.swf"

 GetRichMediaItemPara(0) return "source=myvideo.mp4&skin=SkinOverAllNoFullNoCaption.swf&skinAutoHide=true&skinBackgroundColor=0x5F5F5F&skinBackgroundAlpha=0.75&volume=1.00".

 so we has 3 assets in item[0]:

 1."VideoPlayer.swf"

 2."myvideo.mp4"

 3."SkinOverAllNoFullNoCaption.swf" 



 this method require professional or premium license. 


### function GetEditType

```java
public final int GetEditType()
```

get type of edit-box. 

**Return**: 

-1: this annotation is not text-box.

 1: normal single line.

2: password.

3: MultiLine edit area. 



 this method require premium license 


### function GetEditMaxlen

```java
public final int GetEditMaxlen()
```

get max-len of edit-box. 

**Return**: 0 if no limit, great than 0 if has limit. 



 this method require premium license 


### function GetEditTextRect

```java
public final boolean GetEditTextRect(
    float[] rect
)
```

get position and size of edit-box. 

**Parameters**: 

  * **rect** 4 elements in order: left, top, right, bottom, in PDF coordinate. 


**Return**: true or false 



 for FreeText annotation, position of edit-box is not the position of annotation.

 so this function is needed for edit-box. this method require premium license 


### function GetEditTextSize

```java
public final float GetEditTextSize()
```

get text size of edit-box and edit field. 

**Return**: size of text, in PDF coordinate system. 



 this method require premium license 


### function SetEditTextSize

```java
public final boolean SetEditTextSize(
    float fsize
)
```

et text size of edit-box and edit field. 

**Parameters**: 

  * **fsize** font size to set. 


**Return**: true or false. 



 this method require premium license 


### function GetEditTextAlign

```java
public final int GetEditTextAlign()
```

get text align of edit-box and edit field. 

**Return**: align of text, 0: left, 1: center, 2: right. 



 this method require premium license 


### function SetEditTextAlign

```java
public final boolean SetEditTextAlign(
    int align
)
```

set text align of edit-box and edit field. 

**Parameters**: 

  * **align** text align value, 0: left, 1: center, 2: right. 


**Return**: true or false. 



 this method require premium license 


### function GetFieldJS

```java
public final String GetFieldJS(
    int idx
)
```

get jsvascript action of fields. 

**Parameters**: 

  * **idx** action index:

 0:'K' performed when the user types a keystroke

 1:'F' to be performed before the field is formatted to display its current value.

 2:'V' to be performed when the field’s value is changed

 3:'C' to be performed to recalculate the value of this field when that of another field changes.


**Return**: javsscript of field's action, mostly a java-script like:



 this method require premium license. 


### function GetFieldFormat

```java
public final String GetFieldFormat()
```

get format of field. 

**Return**: format of field, mostly a java-script like:

 AFDate_FormatEx("dd/mm/yy");

 most common java script function invoked as: AFNumber_Format

 AFDate_Format

 AFTime_Format

 AFSpecial_Format

 AFPercent_Format

 and so on. 



 this method require premium license 


### function GetEditTextColor

```java
public final int GetEditTextColor()
```

get text color for edit-box annotation.include text field and free-text. 

**Return**: 0 or color, format as 0xAARRGGBB. 



 this method require premium license 


### function SetEditTextColor

```java
public final boolean SetEditTextColor(
    int color
)
```

set text color for edit-box annotation.include text field and free-text   this method require premium license 

**Parameters**: 

  * **color** color format as 0xRRGGBB, alpha channel are ignored. 


**Return**: true or false. 

### function GetEditText

```java
public final String GetEditText()
```

get contents of edit-box. 

**Return**: content in edit-box 



 this method require premium license 


### function SetEditText

```java
public final boolean SetEditText(
    String text
)
```

set value of edit-box. 

**Parameters**: 

  * **text** contents to be set.

in MultiLine mode: '\r' or '

' means change line.

in password mode the edit box always display "*". 


**Return**: true or false. 



 you should re-render page to display modified data.

 this method require premium license.

 Notice: this method not check format as GetEditTextFormat. developers shall check format by developer self. 


### function SetEditText

```java
public final boolean SetEditText(
    String value,
    String formatted
)
```

set value and appearance of edit-box. 

**Parameters**: 

  * **value** value to be set. 
  * **formatted** formatted appearance string that to be displayed in edit-box. 


**Return**: true or false. 



 you should re-render page to display modified data.

 this method require premium license.


### function SetEditFont

```java
public final boolean SetEditFont(
    DocFont font
)
```

set font of edittext. 

**Parameters**: 

  * **font** [DocFont](com.radaee.pdf.Document.DocFont) object from [Document.NewFontCID()](com.radaee.pdf.Document#function-newfontcid). 


**Return**: true or false. 



 you should re-render page to display modified data.

 this method require premium license.


### function GetComboItemCount

```java
public final int GetComboItemCount()
```

get item count of combo-box. 

**Return**: -1: this is not combo. otherwise: items count. 



 this method require premium license 


### function GetComboItem

```java
public final String GetComboItem(
    int item
)
```

get an item of combo-box. 

**Parameters**: 

  * **item** 0 based item index. range:[0, GetAnnotComboItemCount()-1] 


**Return**: null if this is not combo-box, "" if no item selected, otherwise the item selected. 



 this method require premium license 


### function GetComboItemVal

```java
public final String GetComboItemVal(
    int item
)
```

get export value of combo-box. 

**Parameters**: 

  * **item** 0 based item index. range:[0, GetAnnotComboItemCount()-1] 


**Return**: null if this is not combo-box, "" if no item selected, otherwise the item selected. 

this method require premium license 


### function GetComboItemSel

```java
public final int GetComboItemSel()
```

get current selected item index of combo-box. 

**Return**: -1 if this is not combo-box or no item selected, otherwise the item index that selected. 



 this method require premium license 


### function SetComboItem

```java
public final boolean SetComboItem(
    int item
)
```

set current selected. 

**Parameters**: 

  * **item** 0 based item index to set. 


**Return**: true or false. 



 you should re-render page to display modified data.

 this method require premium license 


### function IsListMultiSel

```java
public final boolean IsListMultiSel()
```

can list select more than 1 item? 

**Return**: true or false. 

### function GetListItemCount

```java
public final int GetListItemCount()
```

get item count of list-box. 

**Return**: -1: this is not a list. otherwise: items count. 



 this method require premium license 


### function GetListItem

```java
public final String GetListItem(
    int item
)
```

get an item of list-box. 

**Parameters**: 

  * **item** 0 based item index. range:[0, [GetListItemCount()](com.radaee.pdf.Page.Annotation#function-getlistitemcount)-1] 


**Return**: null if this is not list-box, "" if no item selected, otherwise the item selected. 



 this method require premium license 


### function GetListItemVal

```java
public final String GetListItemVal(
    int item
)
```

get export value of list-box item. 

**Parameters**: 

  * **item** 0 based item index. range:[0, [GetListItemCount()](com.radaee.pdf.Page.Annotation#function-getlistitemcount)-1] 


**Return**: null if this is not list-box, "" if no item selected, otherwise the item selected. 



 this method require premium license 


### function RemoveListItem

```java
public final boolean RemoveListItem(
    int item
)
```

only works under premium license. 

**Parameters**: 

  * **item** 


**Return**: 

### function InsertListItem

```java
public final boolean InsertListItem(
    int item,
    String val,
    String txt
)
```

only works under premium license. 

**Parameters**: 

  * **item** index of items, range [0, liet_item_count] 
  * **val** export string. 
  * **txt** display string. 


**Return**: 

### function RemoveComboItem

```java
public final boolean RemoveComboItem(
    int item
)
```

only works under premium license. 

**Parameters**: 

  * **item** 


**Return**: 

### function InsertComboItem

```java
public final boolean InsertComboItem(
    int item,
    String val,
    String txt
)
```

only works under premium license. 

**Parameters**: 

  * **item** index of items, range [0, liet_item_count] 
  * **val** export string. 
  * **txt** display string. 


**Return**: 

### function IsReadOnly

```java
public final boolean IsReadOnly()
```

is this annotation read-only? 

**Return**: if annotation is field, return field property. otherwise return annotation property. 

### function SetReadOnly

```java
public final void SetReadOnly(
    boolean read_only
)
```

if annotation is field, then set field property   otherwise, set annotation property. 

**Parameters**: 

  * **read_only** 


### function GetListSels

```java
public final int[] GetListSels()
```

get selected indexes of list-box. 

**Return**: null if it is not a list-box, or no items selected. 



 this method require premium license 


### function SetListSels

```java
public final boolean SetListSels(
    int[] items
)
```

set selects of list-box this method require premium license 

**Parameters**: 

  * **items** 0 based indexes of items. 


**Return**: true or false 

### function GetCheckStatus

```java
public final int GetCheckStatus()
```

get status of check-box and radio-box. 

**Return**: 

-1 if annotation is not valid control.

0 if check-box is not checked.

1 if check-box checked.

2 if radio-box is not checked.

3 if radio-box checked. 



 this method require premium license 


### function GetCheckValue

```java
public final String GetCheckValue()
```

get export value of check-box or radio-box this method require premium license 

**Return**: string value. 

### function SetCheckValue

```java
public final boolean SetCheckValue(
    boolean check
)
```

set value to check-box. 

**Parameters**: 

  * **check** true or false. 


**Return**: true or false. 



 you should re-render page to display modified data.

 this method require premium license 


### function SetRadio

```java
public final boolean SetRadio()
```

check the radio-box and deselect others in radio group. 

**Return**: true or false. 



 you should re-render page to display modified data.

 this method require premium license 


### function GetSignStatus

```java
public final int GetSignStatus()
```

get status of signature field. 

**Return**: -1 if this is not signature field

 0 if not signed.

 1 if signed. 



 this method require premium license 


### function GetSign

```java
public final Sign GetSign()
```


### function GetReset

```java
public final boolean GetReset()
```

check if the annotation is reset button?   this method require premium license 

**Return**: true or false. 

### function SetReset

```java
public final boolean SetReset()
```

perform the button and reset the form. 

**Return**: true or false. 



 you should re-render page to display modified data.

 this method require premium license 


### function GetSubmitTarget

```java
public final String GetSubmitTarget()
```

get annotation submit target. 

**Return**: null if this is not submit button. 



 this method require premium license 


### function GetSubmitPara

```java
public final String GetSubmitPara()
```

get annotation submit parameters. 

**Return**: null if this is not submit button. 



 mail mode: return whole XML string for form data.

 other mode: url data likes: "para1=xxx&para2=xxx".

 this method require premium license 


### function GetFillColor

```java
public final int GetFillColor()
```

get fill color of square/circle/highlight/line/ploygon/polyline/sticky text/free text/text field annotation. 

**Return**: color value formatted as 0xAARRGGBB, if 0 returned, means false. 



 this method require professional or premium license 


### function SetFillColor

```java
public final boolean SetFillColor(
    int color
)
```

set fill color of square/circle/highlight/line/ploygon/polyline/sticky text/free text/text field annotation. 

**Parameters**: 

  * **color** color value formatted as 0xAARRGGBB. 


**Return**: true or false 



 you need render page again to show modified annotation.

 this method require professional or premium license 


### function GetStrokeColor

```java
public final int GetStrokeColor()
```

get stroke color of square/circle/ink/line/underline/Squiggly/strikeout/ploygon/polyline/free text/text field annotation. 

**Return**: color value formatted as 0xAARRGGBB, if 0 returned, means false. 



 this method require professional or premium license 


### function SetStrokeColor

```java
public final boolean SetStrokeColor(
    int color
)
```

set stroke color of square/circle/ink/line/underline/Squiggly/strikeout/ploygon/polyline/free text/text field annotation. 

**Parameters**: 

  * **color** color value formatted as 0xAARRGGBB, if alpha channel is too less or 0, return false. 


**Return**: true or false 



 you need render page again to show modified annotation.

 this method require professional or premium license 


### function GetStrokeWidth

```java
public final float GetStrokeWidth()
```

get stroke width of square/circle/ink/line/ploygon/polyline/free text/text field annotation. 

**Return**: width value in PDF coordinate, or 0 if error. 



 for free text annotation: width of edit-box border

 this method require professional or premium license 


### function SetStrokeWidth

```java
public final boolean SetStrokeWidth(
    float width
)
```

set stroke width of square/circle/ink/line/ploygon/polyline/free text/text field annotation. 

**Parameters**: 

  * **width** stroke width in PDF coordinate. 


**Return**: true or false 



 for free text annotation: width of edit-box border

 you need render page again to show modified annotation.

 this method require professional or premium license 


### function SetStrokeDash

```java
public final boolean SetStrokeDash(
    float[] dash
)
```

set stroke dash of square/circle/ink/line/ploygon/polyline/free text/text field annotation. 

**Parameters**: 

  * **dash** stroke dash units. 


**Return**: true or false 



 for free text or text field annotation: dash of edit-box border

 you need render page again to show modified annotation.

 this method require professional or premium license 


### function GetStrokeDash

```java
public final float[] GetStrokeDash()
```


### function GetInkPath

```java
public final Path GetInkPath()
```

get [Path]() object from [Ink](com.radaee.pdf.Ink) annotation. 

**Return**: a new [Path](com.radaee.pdf.Path) object, you need invoke [Path.Destroy()](com.radaee.pdf.Path#function-destroy) to free memory. 



 this method require professional or premium license 


### function SetInkPath

```java
public final boolean SetInkPath(
    Path path
)
```

set [Path]() to [Ink](com.radaee.pdf.Ink) annotation. 

**Parameters**: 

  * **path** [Path](com.radaee.pdf.Path) object. 


**Return**: true or false. 



 you need render page again to show modified annotation.

 this method require professional or premium license 


### function GetPolygonPath

```java
public final Path GetPolygonPath()
```

get [Path]() object from Polygon annotation. 

**Return**: a new [Path](com.radaee.pdf.Path) object, you need invoke [Path.Destroy()](com.radaee.pdf.Path#function-destroy) to free memory. 



 this method require professional or premium license 


### function SetPolygonPath

```java
public final boolean SetPolygonPath(
    Path path
)
```

set [Path]() to Polygon annotation. 

**Parameters**: 

  * **path** [Path](com.radaee.pdf.Path) object. 


**Return**: true or false. 



 you need render page again to show modified annotation.

 this method require professional or premium license 


### function GetPolylinePath

```java
public final Path GetPolylinePath()
```

get [Path]() object from Polyline annotation. 

**Return**: a new [Path](com.radaee.pdf.Path) object, you need invoke [Path.Destroy()](com.radaee.pdf.Path#function-destroy) to free memory. 



 this method require professional or premium license 


### function SetPolylinePath

```java
public final boolean SetPolylinePath(
    Path path
)
```

set [Path]() to Polyline annotation. 

**Parameters**: 

  * **path** [Path](com.radaee.pdf.Path) object. 


**Return**: true or false. 



 you need render page again to show modified annotation.

 this method require professional or premium license 


### function GetLinePoint

```java
public final float[] GetLinePoint(
    int idx
)
```

get point of line annotation. 

**Parameters**: 

  * **idx** 0: start point, others: end point. 


**Return**: array as [x,y], or null. 



 this method require professional or premium license 


### function SetLinePoint

```java
public final boolean SetLinePoint(
    float x1,
    float y1,
    float x2,
    float y2
)
```


### function GetLineStyle

```java
public final int GetLineStyle()
```

get line style of line or polyline annotation. 

**Return**: (ret >> 16) is style of end point, (ret & 0xffff) is style of start point. 



 this method require professional or premium license 


### function SetLineStyle

```java
public final boolean SetLineStyle(
    int style
)
```

set line style of line or polyline annotation. 

**Parameters**: 

  * **style** (style >> 16) is style of end point, (style & 0xffff) is style of start point. 


**Return**: true or false. 



 this method require professional or premium license 


### function SetIcon

```java
public final boolean SetIcon(
    int icon
)
```

set icon for sticky text note/file attachment/Rubber Stamp annotation. 

**Parameters**: 

  * **icon** icon value depends on annotation type.
**For sticky text note:**

 0: Note

 1: Comment

 2: Key

 3: Help

 4: NewParagraph

 5: Paragraph

 6: Insert

 7: Check

 8: Circle

 9: Cross
**For file attachment:**

 0: PushPin

 1: Graph

 2: Paperclip

 3: Tag
**For Rubber Stamp:**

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



 you need render page again to show modified annotation.

 this method require professional or premium license 


### function SetIcon

```java
public final boolean SetIcon(
    String name,
    DocForm form
)
```

set customized icon for: sticky text note/file attachment annotation, and unsigned signature field. 

**Parameters**: 

  * **name** customized icon name. 
  * **form** [DocForm](com.radaee.pdf.Document.DocForm) object return from [Document.NewForm()](com.radaee.pdf.Document#function-newform); 


**Return**: true or false. 

### function GetIcon

```java
public final int GetIcon()
```

get icon value for sticky text note/file attachment/Rubber Stamp annotation. 

**Return**: icon value depends on annotation type.
**For sticky text note:**

 0: Note

 1: Comment

 2: Key

 3: Help

 4: NewParagraph

 5: Paragraph

 6: Insert

 7: Check

 8: Circle

 9: Cross
**For file attachment:**

 0: PushPin

 1: Graph

 2: Paperclip

 3: Tag
**For Rubber Stamp:**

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



 this method require professional or premium license 


### function RemoveFromPage

```java
public final boolean RemoveFromPage()
```

remove annotation   you should render page again to display modified data. 

**Return**: true or false 



 this method require professional or premium license 


### function flateFromPage

```java
public final boolean flateFromPage()
```

flate single annotation   you should render page again to display modified data. 

**Return**: true or false 



 this method require professional or premium license 


### function Export

```java
public final byte[] Export()
```

export data from annotation. 

**Return**: a PDF object save to memory(byte array). 



 a premium license is required for this method. 


### function SignField

```java
public final int SignField(
    DocForm form,
    String cert_file,
    String pswd,
    String name,
    String reason,
    String location,
    String contact
)
```

sign the empty field and save the PDF file. 

**Parameters**: 

  * **form** appearance icon for signature 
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



 if the signature field is not empty(signed), it will return failed.

 this method require premium license. 


## Protected Functions Documentation

### function Annotation

```java
protected Annotation(
    Page annot_page,
    long annot_hand
)
```


## Protected Attributes Documentation

### variable hand

```java
long hand;
```


### variable page

```java
Page page;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
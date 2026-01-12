---
title: com.radaee.pdf.SuperDoc
summary: managed many Documents as 1 Document object. 

---

# com.radaee.pdf.SuperDoc



managed many Documents as 1 [Document](com.radaee.pdf.Document) object.  [More...](#detailed-description)

Inherits from [com.radaee.pdf.Document](com.radaee.pdf.Document)

## Public Classes

|                | Name           |
| -------------- | -------------- |
| class | **[PageInfo](com.radaee.pdf.SuperDoc.PageInfo)**  |
| class | **[DocInfo](com.radaee.pdf.SuperDoc.DocInfo)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SuperDoc](com.radaee.pdf.SuperDoc#function-superdoc)**([DocInfo](com.radaee.pdf.SuperDoc.DocInfo)[] pdfs, boolean legacy)<br>Initialize [SuperDoc](com.radaee.pdf.SuperDoc) object.  |
| boolean | **[IsOpened](com.radaee.pdf.SuperDoc#function-isopened)**()<br>check if opened.  |
| int | **[Create](com.radaee.pdf.SuperDoc#function-create)**(String path)<br>create a empty PDF document  |
| int | **[CreateForStream](com.radaee.pdf.SuperDoc#function-createforstream)**([PDFStream](com.radaee.pdf.Document.PDFStream) stream)<br>create a empty PDF document  |
| boolean | **[SetCache](com.radaee.pdf.SuperDoc#function-setcache)**(String path)<br>set cache file to PDF.  |
| void | **[SetFontDel](com.radaee.pdf.SuperDoc#function-setfontdel)**([PDFFontDelegate](com.radaee.pdf.Document.PDFFontDelegate) del)<br>set font delegate to PDF.  |
| int | **[Open](com.radaee.pdf.SuperDoc#function-open)**(String path, String password)<br>open document.  |
| int | **[OpenMem](com.radaee.pdf.SuperDoc#function-openmem)**(byte[] data, String password)<br>open document in memory.  |
| int | **[OpenStream](com.radaee.pdf.SuperDoc#function-openstream)**([PDFStream](com.radaee.pdf.Document.PDFStream) stream, String password)<br>open document from stream.  |
| int | **[GetPermission](com.radaee.pdf.SuperDoc#function-getpermission)**()<br>get permission of PDF, this value defined in PDF reference 1.7   mostly, it means the permission from encryption.  |
| int | **[GetPerm](com.radaee.pdf.SuperDoc#function-getperm)**()<br>get permission of PDF, this value defined in "Perm" entry in Catalog object.  |
| String | **[ExportForm](com.radaee.pdf.SuperDoc#function-exportform)**()<br>export form data as xml string.  |
| void | **[Close](com.radaee.pdf.SuperDoc#function-close)**()<br>close the document.  |
| [Page](com.radaee.pdf.Page) | **[GetPage](com.radaee.pdf.SuperDoc#function-getpage)**(int pageno)<br>get a [Page](com.radaee.pdf.Page) object for page NO.  |
| int | **[GetPageCount](com.radaee.pdf.SuperDoc#function-getpagecount)**()<br>get pages count.  |
| float | **[GetPageWidth](com.radaee.pdf.SuperDoc#function-getpagewidth)**(int pageno)<br>get page width by page NO.  |
| float | **[GetPageHeight](com.radaee.pdf.SuperDoc#function-getpageheight)**(int pageno)<br>get page height by page NO.  |
| String | **[GetMeta](com.radaee.pdf.SuperDoc#function-getmeta)**(String tag)<br>get meta data of document.  |
| byte[] | **[GetID](com.radaee.pdf.SuperDoc#function-getid)**(int index)<br>get id of document.  |
| boolean | **[SetMeta](com.radaee.pdf.SuperDoc#function-setmeta)**(String tag, String val)<br>set meta data for document.  |
| [Outline](com.radaee.pdf.Document.Outline) | **[GetOutlines](com.radaee.pdf.SuperDoc#function-getoutlines)**()<br>get first root outline item.  |
| boolean | **[CanSave](com.radaee.pdf.SuperDoc#function-cansave)**()<br>check if document can be modified or saved.  |
| boolean | **[Save](com.radaee.pdf.SuperDoc#function-save)**()<br>save the document.  |
| boolean | **[SaveAs](com.radaee.pdf.SuperDoc#function-saveas)**(String path, boolean rem_sec)<br>save as the document to another file.  |
| boolean | **[EncryptAs](com.radaee.pdf.SuperDoc#function-encryptas)**(String dst, String upswd, String opswd, int perm, int method, byte[] id)<br>encrypt document and save as the document to another file.  |
| boolean | **[IsEncrypted](com.radaee.pdf.SuperDoc#function-isencrypted)**()<br>check if document is encrypted.  |
| boolean | **[NewRootOutline](com.radaee.pdf.SuperDoc#function-newrootoutline)**(String label, int pageno, float top)<br>new a root outline to document, it insert first root outline to [Document](com.radaee.pdf.Document).  |
| [ImportContext](com.radaee.pdf.Document.ImportContext) | **[ImportStart](com.radaee.pdf.SuperDoc#function-importstart)**([Document](com.radaee.pdf.Document#function-document) src)<br>Start import operations, import page from src   a premium license is needed for this method.  |
| boolean | **[ImportPage](com.radaee.pdf.SuperDoc#function-importpage)**([ImportContext](com.radaee.pdf.Document.ImportContext) ctx, int srcno, int dstno)<br>import a page to the document.  |
| [Page](com.radaee.pdf.Page) | **[NewPage](com.radaee.pdf.SuperDoc#function-newpage)**(int pageno, float w, float h)<br>insert a page to [Document](com.radaee.pdf.Document)   if pagheno >= page_count, it do same as append.  |
| boolean | **[RemovePage](com.radaee.pdf.SuperDoc#function-removepage)**(int pageno)<br>remove page by page NO.  |
| boolean | **[MovePage](com.radaee.pdf.SuperDoc#function-movepage)**(int pageno1, int pageno2)<br>move the page to other position.  |
| [DocFont](com.radaee.pdf.Document.DocFont) | **[NewFontCID](com.radaee.pdf.SuperDoc#function-newfontcid)**(String font_name, int style)<br>create a font object, used to write texts.  |
| [DocGState](com.radaee.pdf.Document.DocGState) | **[NewGState](com.radaee.pdf.SuperDoc#function-newgstate)**()<br>create a ExtGraphicState object, used to set alpha values.  |
| [DocImage](com.radaee.pdf.Document.DocImage) | **[NewImage](com.radaee.pdf.SuperDoc#function-newimage)**(Bitmap bmp, boolean has_alpha)<br>create an image from Bitmap object.  |
| [DocImage](com.radaee.pdf.Document.DocImage) | **[NewImageJPEG](com.radaee.pdf.SuperDoc#function-newimagejpeg)**(String path)<br>create an image from JPEG/JPG file.  |
| [DocImage](com.radaee.pdf.Document.DocImage) | **[NewImageJPX](com.radaee.pdf.SuperDoc#function-newimagejpx)**(String path)<br>create an image from JPX/JPEG 2k file.  |
| boolean | **[ChangePageRect](com.radaee.pdf.SuperDoc#function-changepagerect)**(int pageno, float dl, float dt, float dr, float db)<br>change page rect.  |
| boolean | **[SetPageRotate](com.radaee.pdf.SuperDoc#function-setpagerotate)**(int pageno, int degree)<br>set page rotate.  |
| byte[] | **[GetSignContents](com.radaee.pdf.SuperDoc#function-getsigncontents)**()<br>get signature contents.  |
| String | **[GetSignFilter](com.radaee.pdf.SuperDoc#function-getsignfilter)**()<br>get signature filter name.  |
| String | **[GetSignSubFilter](com.radaee.pdf.SuperDoc#function-getsignsubfilter)**()<br>get sub filter name of signature.  |
| int[] | **[GetSignByteRange](com.radaee.pdf.SuperDoc#function-getsignbyterange)**()<br>get byte ranges from PDF file, to get digest.  |
| int | **[CheckSignByteRange](com.radaee.pdf.SuperDoc#function-checksignbyterange)**()<br>check object defined in signature("Data" entry), is in byte ranges defined in signature.  |
| float[] | **[GetPagesMaxSize](com.radaee.pdf.SuperDoc#function-getpagesmaxsize)**()<br>get max width and max height of all pages.  |
| [Page](com.radaee.pdf.Page) | **[GetPage0](com.radaee.pdf.SuperDoc#function-getpage0)**()<br>fast get first page, used in first page thumbnail generating.  |
| long | **[CreateVNPage](com.radaee.pdf.SuperDoc#function-createvnpage)**(int pageno, int cw, int ch, Bitmap.Config format) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.pdf.SuperDoc#function-finalize)**() |

## Additional inherited members

**Public Classes inherited from [com.radaee.pdf.Document](com.radaee.pdf.Document)**

|                | Name           |
| -------------- | -------------- |
| interface | **[PDFFontDelegate](com.radaee.pdf.Document.PDFFontDelegate)**  |
| interface | **[PDFJSDelegate](com.radaee.pdf.Document.PDFJSDelegate)**  |
| interface | **[PDFStream](com.radaee.pdf.Document.PDFStream)**  |
| class | **[ImportContext](com.radaee.pdf.Document.ImportContext)**  |
| class | **[Outline](com.radaee.pdf.Document.Outline)**  |
| class | **[DocFont](com.radaee.pdf.Document.DocFont)**  |
| class | **[DocGState](com.radaee.pdf.Document.DocGState)**  |
| class | **[DocImage](com.radaee.pdf.Document.DocImage)**  |
| class | **[DocForm](com.radaee.pdf.Document.DocForm)**  |

**Public Functions inherited from [com.radaee.pdf.Document](com.radaee.pdf.Document)**

|                | Name           |
| -------------- | -------------- |
| [Obj](com.radaee.pdf.adv.Obj) | **[Advance_GetObj](com.radaee.pdf.Document#function-advance-getobj)**([Ref](com.radaee.pdf.adv.Ref) ref)<br>advanced function to get object from [Document](com.radaee.pdf.Document) to edit.  |
| [Ref](com.radaee.pdf.adv.Ref) | **[Advance_NewIndirectObj](com.radaee.pdf.Document#function-advance-newindirectobj)**()<br>advanced function to create an empty indirect object to edit.  |
| [Ref](com.radaee.pdf.adv.Ref) | **[Advance_NewIndirectAndCopyObj](com.radaee.pdf.Document#function-advance-newindirectandcopyobj)**([Obj](com.radaee.pdf.adv.Obj) obj)<br>advanced function to create an indirect object, and then copy source object to this indirect object.  |
| [Ref](com.radaee.pdf.adv.Ref) | **[Advance_NewFlateStream](com.radaee.pdf.Document#function-advance-newflatestream)**(byte[] source)<br>advanced function to create a stream using zflate compression(zlib).  |
| [Ref](com.radaee.pdf.adv.Ref) | **[Advance_NewRawStream](com.radaee.pdf.Document#function-advance-newrawstream)**(byte[] source)<br>advanced function to create a stream using raw data.  |
| [Ref](com.radaee.pdf.adv.Ref) | **[Advance_GetRef](com.radaee.pdf.Document#function-advance-getref)**()<br>advanced function to get reference of catalog object(root object of PDF).  |
| void | **[Advance_Reload](com.radaee.pdf.Document#function-advance-reload)**()<br>advanced function to reload document objects.  |
| | **[Document](com.radaee.pdf.Document#function-document)**() |
| | **[Document](com.radaee.pdf.Document#function-document)**(long hand)<br>inner function.  |
| boolean | **[RunJS](com.radaee.pdf.Document#function-runjs)**(String js, [PDFJSDelegate](com.radaee.pdf.Document.PDFJSDelegate) del)<br>run javascript, NOTICE:considering some complex js, this method is not thread-safe.  |
| int | **[GetEmbedFilesCount](com.radaee.pdf.Document#function-getembedfilescount)**()<br>get embed files count, for document level.  |
| String | **[GetEmbedFileName](com.radaee.pdf.Document#function-getembedfilename)**(int index)<br>get name of embed file.  |
| String | **[GetEmbedFileDesc](com.radaee.pdf.Document#function-getembedfiledesc)**(int index)<br>get Description of embed file.  |
| boolean | **[GetEmbedFileData](com.radaee.pdf.Document#function-getembedfiledata)**(int index, String save_path)<br>get embed file data, and save to save_path  |
| int | **[GetJSCount](com.radaee.pdf.Document#function-getjscount)**()<br>get java script count, for document level.  |
| String | **[GetJSName](com.radaee.pdf.Document#function-getjsname)**(int index)<br>get name of javascript.  |
| String | **[GetJS](com.radaee.pdf.Document#function-getjs)**(int index)<br>get javascript.  |
| int | **[GetLinearizedStatus](com.radaee.pdf.Document#function-getlinearizedstatus)**()<br>get linearizied status.  |
| String | **[GetPageLabel](com.radaee.pdf.Document#function-getpagelabel)**(int pageno)<br>get label of page  |
| String | **[GetXMP](com.radaee.pdf.Document#function-getxmp)**()<br>get XMP string from document.  |
| boolean | **[SetXMP](com.radaee.pdf.Document#function-setxmp)**(String xmp)<br>set XMP string from document.  |
| [DocImage](com.radaee.pdf.Document.DocImage) | **[NewImageByMem](com.radaee.pdf.Document#function-newimagebymem)**(byte[] data, int len)<br>create an image from JPEG/JPG byte array.  |
| [DocForm](com.radaee.pdf.Document.DocForm) | **[NewForm](com.radaee.pdf.Document#function-newform)**()<br>new a form from [Document](com.radaee.pdf.Document) level.  |
| int | **[VerifySign](com.radaee.pdf.Document#function-verifysign)**([Sign](com.radaee.pdf.Sign) sign)<br>verify the signature   a premium license is required for this method.  |
| void | **[SetOpenFlag](com.radaee.pdf.Document#function-setopenflag)**(int flag)<br>a static method set open flag.  |
| void | **[BundleSave](com.radaee.pdf.Document#function-bundlesave)**(Bundle bundle, [Document](com.radaee.pdf.Document#function-document) doc) |
| [Document](com.radaee.pdf.Document#function-document) | **[BundleRestore](com.radaee.pdf.Document#function-bundlerestore)**(Bundle bundle) |

**Protected Attributes inherited from [com.radaee.pdf.Document](com.radaee.pdf.Document)**

|                | Name           |
| -------------- | -------------- |
| long | **[hand_val](com.radaee.pdf.Document#variable-hand-val)**  |


## Detailed Description

```java
public class com.radaee.pdf.SuperDoc;
```

managed many Documents as 1 [Document](com.radaee.pdf.Document) object. 

**Author**: radaee 
## Public Functions Documentation

### function SuperDoc

```java
public SuperDoc(
    DocInfo[] pdfs,
    boolean legacy
)
```

Initialize [SuperDoc](com.radaee.pdf.SuperDoc) object. 

**Parameters**: 

  * **pdfs** all information of PDF files. 
  * **legacy** is legacy mode? in legacy mode, all documents will open in constructor, and keep document objects till close().

 if not in legacy mode, document objects will load in dynamic way, that mean less memory cost, but may slower that legacy mode. 


### function IsOpened

```java
public boolean IsOpened()
```

check if opened. 

**Return**: true or false. 

**Reimplements**: [com.radaee.pdf.Document.IsOpened](com.radaee.pdf.Document#function-isopened)


### function Create

```java
public int Create(
    String path
)
```

create a empty PDF document 

**Parameters**: 

  * **path** path to create 


**Return**: 0 or less than 0 means failed, same as Open. 

**Reimplements**: [com.radaee.pdf.Document.Create](com.radaee.pdf.Document#function-create)


### function CreateForStream

```java
public int CreateForStream(
    PDFStream stream
)
```

create a empty PDF document 

**Parameters**: 

  * **stream** stream to create 


**Return**: 0 or less than 0 means failed, same as Open. 

**Reimplements**: [com.radaee.pdf.Document.CreateForStream](com.radaee.pdf.Document#function-createforstream)


### function SetCache

```java
public boolean SetCache(
    String path
)
```

set cache file to PDF. 

**Parameters**: 

  * **path** a path to save some temporary data, compressed images and so on 


**Return**: true or false 

**Reimplements**: [com.radaee.pdf.Document.SetCache](com.radaee.pdf.Document#function-setcache)




 a premium license is needed for this method. 


### function SetFontDel

```java
public void SetFontDel(
    PDFFontDelegate del
)
```

set font delegate to PDF. 

**Parameters**: 

  * **del** delegate for font mapping, or null to remove delegate. 


**Reimplements**: [com.radaee.pdf.Document.SetFontDel](com.radaee.pdf.Document#function-setfontdel)




 a professional or premium license is needed for this method. 


### function Open

```java
public int Open(
    String path,
    String password
)
```

open document. 

**Parameters**: 

  * **path** PDF file to be open. 
  * **password** password or null. 


**Return**: error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error 

**Reimplements**: [com.radaee.pdf.Document.Open](com.radaee.pdf.Document#function-open)




 first time, SDK try password as user password, and then try password as owner password. 


### function OpenMem

```java
public int OpenMem(
    byte[] data,
    String password
)
```

open document in memory. 

**Parameters**: 

  * **data** data for whole PDF file in byte array. developers should retain array data, till document closed. 
  * **password** password or null. 


**Return**: error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error 

**Reimplements**: [com.radaee.pdf.Document.OpenMem](com.radaee.pdf.Document#function-openmem)


first time, SDK try password as user password, and then try password as owner password. 


### function OpenStream

```java
public int OpenStream(
    PDFStream stream,
    String password
)
```

open document from stream. 

**Parameters**: 

  * **stream** [PDFStream](com.radaee.pdf.Document.PDFStream) object. 
  * **password** password or null. 


**Return**: error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error 

**Reimplements**: [com.radaee.pdf.Document.OpenStream](com.radaee.pdf.Document#function-openstream)


first time, SDK try password as user password, and then try password as owner password. 


### function GetPermission

```java
public int GetPermission()
```

get permission of PDF, this value defined in PDF reference 1.7   mostly, it means the permission from encryption. 

**Return**: permission flags 

**Reimplements**: [com.radaee.pdf.Document.GetPermission](com.radaee.pdf.Document#function-getpermission)




 this method need a professional or premium license. bit 1-2 reserved

 bit 3(0x4) print

 bit 4(0x8) modify

 bit 5(0x10) extract text or image

 others: see PDF reference 


### function GetPerm

```java
public int GetPerm()
```

get permission of PDF, this value defined in "Perm" entry in Catalog object. 

**Return**: 0 means not defined

 1 means can't modify

 2 means can modify some form fields

 3 means can do any modify

**Reimplements**: [com.radaee.pdf.Document.GetPerm](com.radaee.pdf.Document#function-getperm)




 mostly, it means the permission from signature.

 this method need a professional or premium license. 


### function ExportForm

```java
public String ExportForm()
```

export form data as xml string. 

**Return**: xml string or null. 

**Reimplements**: [com.radaee.pdf.Document.ExportForm](com.radaee.pdf.Document#function-exportform)




 this method need premium license. 


### function Close

```java
public void Close()
```

close the document. 

**Reimplements**: [com.radaee.pdf.Document.Close](com.radaee.pdf.Document#function-close)


### function GetPage

```java
public Page GetPage(
    int pageno
)
```

get a [Page](com.radaee.pdf.Page) object for page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, [GetPageCount()](com.radaee.pdf.SuperDoc#function-getpagecount)-1] 


**Return**: [Page](com.radaee.pdf.Page) object 

**Reimplements**: [com.radaee.pdf.Document.GetPage](com.radaee.pdf.Document#function-getpage)


### function GetPageCount

```java
public int GetPageCount()
```

get pages count. 

**Return**: pages count. 

**Reimplements**: [com.radaee.pdf.Document.GetPageCount](com.radaee.pdf.Document#function-getpagecount)


### function GetPageWidth

```java
public float GetPageWidth(
    int pageno
)
```

get page width by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, [GetPageCount()](com.radaee.pdf.SuperDoc#function-getpagecount)-1] 


**Return**: width value. 

**Reimplements**: [com.radaee.pdf.Document.GetPageWidth](com.radaee.pdf.Document#function-getpagewidth)


### function GetPageHeight

```java
public float GetPageHeight(
    int pageno
)
```

get page height by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, [GetPageCount()](com.radaee.pdf.SuperDoc#function-getpagecount)-1] 


**Return**: height value. 

**Reimplements**: [com.radaee.pdf.Document.GetPageHeight](com.radaee.pdf.Document#function-getpageheight)


### function GetMeta

```java
public String GetMeta(
    String tag
)
```

get meta data of document. 

**Parameters**: 

  * **tag** Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate".

or you can pass any key that self-defined. 


**Return**: Meta string value, or null. 

**Reimplements**: [com.radaee.pdf.Document.GetMeta](com.radaee.pdf.Document#function-getmeta)


### function GetID

```java
public byte[] GetID(
    int index
)
```

get id of document. 

**Parameters**: 

  * **index** must 0 or 1, 0 means first 16 bytes, 1 means last 16 bytes. 


**Return**: bytes or null if no id for this document. 

**Reimplements**: [com.radaee.pdf.Document.GetID](com.radaee.pdf.Document#function-getid)


### function SetMeta

```java
public boolean SetMeta(
    String tag,
    String val
)
```

set meta data for document. 

**Parameters**: 

  * **tag** Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate".

or you can pass any key that self-defined. 
  * **val** string value. 


**Return**: true or false. 

**Reimplements**: [com.radaee.pdf.Document.SetMeta](com.radaee.pdf.Document#function-setmeta)




 this method valid only in premium version. 


### function GetOutlines

```java
public Outline GetOutlines()
```

get first root outline item. 

**Return**: handle value of first root outline item. or null if no outlines.

**Reimplements**: [com.radaee.pdf.Document.GetOutlines](com.radaee.pdf.Document#function-getoutlines)


### function CanSave

```java
public boolean CanSave()
```

check if document can be modified or saved. 

**Return**: true or false. 

**Reimplements**: [com.radaee.pdf.Document.CanSave](com.radaee.pdf.Document#function-cansave)




 this always return false, if no license actived. 


### function Save

```java
public boolean Save()
```

save the document. 

**Return**: true or false 

**Reimplements**: [com.radaee.pdf.Document.Save](com.radaee.pdf.Document#function-save)




 this always return false, if no license actived. 


### function SaveAs

```java
public boolean SaveAs(
    String path,
    boolean rem_sec
)
```

save as the document to another file. 

**Parameters**: 

  * **path** path to save. 
  * **rem_sec** remove security info? 


**Return**: true or false. 

**Reimplements**: [com.radaee.pdf.Document.SaveAs](com.radaee.pdf.Document#function-saveas)




 this method need professional or premium license. 


### function EncryptAs

```java
public boolean EncryptAs(
    String dst,
    String upswd,
    String opswd,
    int perm,
    int method,
    byte[] id
)
```

encrypt document and save as the document to another file. 

**Parameters**: 

  * **dst** path to save， same as path parameter of SaveAs. 
  * **upswd** user password, can be null. 
  * **opswd** owner password, can be null. 
  * **perm** permission to set, same as [GetPermission()](com.radaee.pdf.SuperDoc#function-getpermission) method.

 bit 1-2 reserved

 bit 3(0x4) print

 bit 4(0x8) modify

 bit 5(0x10) extract text or image

 others: see PDF reference 
  * **method** reserved, currently only AES with V=4 and R=4 mode can be working. 
  * **id** must be 32 bytes for file ID. it is divided to 2 array in native library, as each 16 bytes. 


**Return**: true or false. 

**Reimplements**: [com.radaee.pdf.Document.EncryptAs](com.radaee.pdf.Document#function-encryptas)




 this method need premium license. 


### function IsEncrypted

```java
public boolean IsEncrypted()
```

check if document is encrypted. 

**Return**: true or false. 

**Reimplements**: [com.radaee.pdf.Document.IsEncrypted](com.radaee.pdf.Document#function-isencrypted)


### function NewRootOutline

```java
public boolean NewRootOutline(
    String label,
    int pageno,
    float top
)
```

new a root outline to document, it insert first root outline to [Document](com.radaee.pdf.Document). 

**Parameters**: 

  * **label** label to display 
  * **pageno** pageno to jump 
  * **top** y position in PDF coordinate 


**Return**: true or false 

**Reimplements**: [com.radaee.pdf.Document.NewRootOutline](com.radaee.pdf.Document#function-newrootoutline)




 the old first root outline, shall be next of this outline. 


### function ImportStart

```java
public ImportContext ImportStart(
    Document src
)
```

Start import operations, import page from src   a premium license is needed for this method. 

**Parameters**: 

  * **src** source [Document](com.radaee.pdf.Document) object that opened. 


**Return**: a context object used in ImportPage. 

**Reimplements**: [com.radaee.pdf.Document.ImportStart](com.radaee.pdf.Document#function-importstart)




 you shall maintenance the source [Document](com.radaee.pdf.Document) object until all pages are imported and ImportContext.Destroy() invoked. 


### function ImportPage

```java
public boolean ImportPage(
    ImportContext ctx,
    int srcno,
    int dstno
)
```

import a page to the document. 

**Parameters**: 

  * **ctx** context object created from ImportStart 
  * **srcno** 0 based page NO. from source [Document](com.radaee.pdf.Document) that passed to ImportStart. 
  * **dstno** 0 based page NO. to insert in this document object. 


**Return**: true or false. 



 a premium license is needed for this method.

 do not forget to invoke ImportContext.Destroy() after all pages are imported. 


### function NewPage

```java
public Page NewPage(
    int pageno,
    float w,
    float h
)
```

insert a page to [Document](com.radaee.pdf.Document)   if pagheno >= page_count, it do same as append. 

**Parameters**: 

  * **pageno** 0 based page NO. 
  * **w** page width in PDF coordinate 
  * **h** page height in PDF coordinate 


**Return**: [Page](com.radaee.pdf.Page) object or null means failed. 

**Reimplements**: [com.radaee.pdf.Document.NewPage](com.radaee.pdf.Document#function-newpage)




 otherwise, insert to pageno.

 a premium license is needed for this method. 


### function RemovePage

```java
public boolean RemovePage(
    int pageno
)
```

remove page by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. 


**Return**: true or false 

**Reimplements**: [com.radaee.pdf.Document.RemovePage](com.radaee.pdf.Document#function-removepage)




 a premium license is needed for this method. 


### function MovePage

```java
public boolean MovePage(
    int pageno1,
    int pageno2
)
```

move the page to other position. 

**Parameters**: 

  * **pageno1** page NO, move from 
  * **pageno2** page NO, move to 


**Return**: true or false 

**Reimplements**: [com.radaee.pdf.Document.MovePage](com.radaee.pdf.Document#function-movepage)




 a premium license is needed for this method. 


### function NewFontCID

```java
public DocFont NewFontCID(
    String font_name,
    int style
)
```

create a font object, used to write texts. 

**Parameters**: 

  * **font_name** 

 font name exists in font list.

 using Global.getFaceCount(), Global.getFaceName() to enumerate fonts. 
  * **style** 

 (style&1) means bold,

 (style&2) means Italic,

 (style&8) means embed,

 (style&16) means vertical writing, mostly used in Asia fonts. 


**Return**: [DocFont](com.radaee.pdf.Document.DocFont) object or null is failed. 

**Reimplements**: [com.radaee.pdf.Document.NewFontCID](com.radaee.pdf.Document#function-newfontcid)




 a premium license is needed for this method. 


### function NewGState

```java
public DocGState NewGState()
```

create a ExtGraphicState object, used to set alpha values. 

**Return**: [DocGState](com.radaee.pdf.Document.DocGState) object or null. 

**Reimplements**: [com.radaee.pdf.Document.NewGState](com.radaee.pdf.Document#function-newgstate)




 a premium license is needed for this method. 


### function NewImage

```java
public DocImage NewImage(
    Bitmap bmp,
    boolean has_alpha
)
```

create an image from Bitmap object. 

**Parameters**: 

  * **bmp** Bitmap object in ARGB_8888 format. 
  * **has_alpha** generate alpha channel information? 


**Return**: [DocImage](com.radaee.pdf.Document.DocImage) object or null. 

**Reimplements**: [com.radaee.pdf.Document.NewImage](com.radaee.pdf.Document#function-newimage)




 a premium license is needed for this method. 


### function NewImageJPEG

```java
public DocImage NewImageJPEG(
    String path
)
```

create an image from JPEG/JPG file. 

**Parameters**: 

  * **path** path to JPEG file. 


**Return**: [DocImage](com.radaee.pdf.Document.DocImage) object or null. 

**Reimplements**: [com.radaee.pdf.Document.NewImageJPEG](com.radaee.pdf.Document#function-newimagejpeg)




 supported image color space:
&ndash;GRAY
&ndash;RGB
&ndash;CMYK

 a premium license is needed for this method. 


### function NewImageJPX

```java
public DocImage NewImageJPX(
    String path
)
```

create an image from JPX/JPEG 2k file. 

**Parameters**: 

  * **path** path to JPX file. 


**Return**: [DocImage](com.radaee.pdf.Document.DocImage) object or null. 

**Reimplements**: [com.radaee.pdf.Document.NewImageJPX](com.radaee.pdf.Document#function-newimagejpx)




 a premium license is needed for this method. 


### function ChangePageRect

```java
public boolean ChangePageRect(
    int pageno,
    float dl,
    float dt,
    float dr,
    float db
)
```

change page rect. 

**Parameters**: 

  * **pageno** 0 based page NO. 
  * **dl** delta to left, page_left += dl; 
  * **dt** delta to top, page_top += dt; 
  * **dr** delta to right, page_right += dr; 
  * **db** delta to bottom, page_bottom += db; 


**Return**: true or false. 

**Reimplements**: [com.radaee.pdf.Document.ChangePageRect](com.radaee.pdf.Document#function-changepagerect)




 a premium license is needed for this method. 


### function SetPageRotate

```java
public boolean SetPageRotate(
    int pageno,
    int degree
)
```

set page rotate. 

**Parameters**: 

  * **pageno** 0 based page NO. 
  * **degree** rotate angle in degree, must be 90 * n. 


**Return**: true or false 

**Reimplements**: [com.radaee.pdf.Document.SetPageRotate](com.radaee.pdf.Document#function-setpagerotate)




 a premium license is needed for this method. 


### function GetSignContents

```java
public byte[] GetSignContents()
```

get signature contents. 

**Return**: byte array which format depends on Filter and SubFilter.

 or null, if not signed for document. 

mostly an encrypted digest.

 this method valid in professional or premium version.


### function GetSignFilter

```java
public String GetSignFilter()
```

get signature filter name. 

**Return**: The name of the preferred signature handler to use.

 Example signature handlers are "Adobe.PPKLite", "Entrust.PPKEF", "CICI.SignIt", and "VeriSign.PPKVS".

 others maybe user defined. 



 this method valid in professional or premium version.


### function GetSignSubFilter

```java
public String GetSignSubFilter()
```

get sub filter name of signature. 

**Return**: name that describes the encoding of the signature value and key information in the signature dictionary.

 like "adbe.x509.rsa_sha1", "adbe.pkcs7.detached", and "adbe.pkcs7.sha1"

 others maybe user defined. 



 this method valid in professional or premium version.


### function GetSignByteRange

```java
public int[] GetSignByteRange()
```

get byte ranges from PDF file, to get digest. 

**Return**: an integer pair array, to record byte ranges.

 each pair describing a range to digest.

 1st element of pair is offset.

 2nd element of pair is length. 



 this method valid in professional or premium version.


### function CheckSignByteRange

```java
public int CheckSignByteRange()
```

check object defined in signature("Data" entry), is in byte ranges defined in signature. 

this method valid in professional or premium version.

 to ensure PDF file modified, mostly you shall(Adobe Standard):


1. invoke this method first.
2. if succeeded, then get signature contents(see GetSignContents).
3. decode public key from contents(see GetSignContents).
4. decode encrypted digest from contents.
5. decrypt digest.1 using public key, for step 4.
6. calculate digest.2 by yourself, using byte ranges(GetSignByteRange).
7. check digest.1 == digest.2 

 -1: unknown or not defined in signature.

 0: check failed, means modified.

 1: check succeeded, means no new objects after signature. 


### function GetPagesMaxSize

```java
public float[] GetPagesMaxSize()
```

get max width and max height of all pages. 

**Return**: 2 elements container width and height values, or null if failed. 

**Reimplements**: [com.radaee.pdf.Document.GetPagesMaxSize](com.radaee.pdf.Document#function-getpagesmaxsize)


### function GetPage0

```java
public Page GetPage0()
```

fast get first page, used in first page thumbnail generating. 

**Return**: [Page](com.radaee.pdf.Page) object or null. 

**Reimplements**: [com.radaee.pdf.Document.GetPage0](com.radaee.pdf.Document#function-getpage0)




 do not use this method for other purpose. 


### function CreateVNPage

```java
public long CreateVNPage(
    int pageno,
    int cw,
    int ch,
    Bitmap.Config format
)
```


**Reimplements**: [com.radaee.pdf.Document.CreateVNPage](com.radaee.pdf.Document#function-createvnpage)


## Protected Functions Documentation

### function finalize

```java
protected void finalize()
```


**Reimplements**: [com.radaee.pdf.Document.finalize](com.radaee.pdf.Document#function-finalize)


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
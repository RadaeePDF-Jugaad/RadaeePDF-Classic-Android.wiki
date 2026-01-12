---
title: com.radaee.pdf.Document
summary: class for PDF Document. 

---

# com.radaee.pdf.Document



class for PDF [Document]().  [More...](#detailed-description)

Inherited by [com.radaee.pdf.SuperDoc](com.radaee.pdf.SuperDoc)

## Public Classes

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

## Public Functions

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
| boolean | **[IsOpened](com.radaee.pdf.Document#function-isopened)**()<br>check if opened.  |
| int | **[Create](com.radaee.pdf.Document#function-create)**(String path)<br>create a empty PDF document  |
| int | **[CreateForStream](com.radaee.pdf.Document#function-createforstream)**([PDFStream](com.radaee.pdf.Document.PDFStream) stream)<br>create a empty PDF document  |
| boolean | **[SetCache](com.radaee.pdf.Document#function-setcache)**(String path)<br>set cache file to PDF.  |
| void | **[SetFontDel](com.radaee.pdf.Document#function-setfontdel)**([PDFFontDelegate](com.radaee.pdf.Document.PDFFontDelegate) del)<br>set font delegate to PDF.  |
| int | **[Open](com.radaee.pdf.Document#function-open)**(String path, String password)<br>open document.  |
| int | **[Open](com.radaee.pdf.Document#function-open)**(String path, String cert_file, String password)<br>open PDF, and decrypt PDF using public-key.  |
| int | **[OpenMem](com.radaee.pdf.Document#function-openmem)**(byte[] data, String password)<br>open document in memory.  |
| int | **[OpenMem](com.radaee.pdf.Document#function-openmem)**(byte[] data, String cert_file, String password)<br>open PDF, and decrypt PDF using public-key.  |
| int | **[OpenStream](com.radaee.pdf.Document#function-openstream)**([PDFStream](com.radaee.pdf.Document.PDFStream) stream, String password)<br>open document from stream.  |
| int | **[OpenStream](com.radaee.pdf.Document#function-openstream)**([PDFStream](com.radaee.pdf.Document.PDFStream) stream, String cert_file, String password) |
| boolean | **[RunJS](com.radaee.pdf.Document#function-runjs)**(String js, [PDFJSDelegate](com.radaee.pdf.Document.PDFJSDelegate) del)<br>run javascript, NOTICE:considering some complex js, this method is not thread-safe.  |
| int | **[GetEmbedFilesCount](com.radaee.pdf.Document#function-getembedfilescount)**()<br>get embed files count, for document level.  |
| String | **[GetEmbedFileName](com.radaee.pdf.Document#function-getembedfilename)**(int index)<br>get name of embed file.  |
| String | **[GetEmbedFileDesc](com.radaee.pdf.Document#function-getembedfiledesc)**(int index)<br>get Description of embed file.  |
| boolean | **[GetEmbedFileData](com.radaee.pdf.Document#function-getembedfiledata)**(int index, String save_path)<br>get embed file data, and save to save_path  |
| int | **[GetJSCount](com.radaee.pdf.Document#function-getjscount)**()<br>get java script count, for document level.  |
| String | **[GetJSName](com.radaee.pdf.Document#function-getjsname)**(int index)<br>get name of javascript.  |
| String | **[GetJS](com.radaee.pdf.Document#function-getjs)**(int index)<br>get javascript.  |
| int | **[GetPermission](com.radaee.pdf.Document#function-getpermission)**()<br>get permission of PDF, this value defined in PDF reference 1.7   mostly, it means the permission from encryption.  |
| int | **[GetPerm](com.radaee.pdf.Document#function-getperm)**()<br>get permission of PDF, this value defined in "Perm" entry in Catalog object.  |
| String | **[ExportForm](com.radaee.pdf.Document#function-exportform)**()<br>export form data as xml string.  |
| void | **[Close](com.radaee.pdf.Document#function-close)**()<br>close the document.  |
| int | **[GetLinearizedStatus](com.radaee.pdf.Document#function-getlinearizedstatus)**()<br>get linearizied status.  |
| [Page](com.radaee.pdf.Page) | **[GetPage0](com.radaee.pdf.Document#function-getpage0)**()<br>fast get first page, used in first page thumbnail generating.  |
| [Page](com.radaee.pdf.Page) | **[GetPage](com.radaee.pdf.Document#function-getpage)**(int pageno)<br>get a [Page]() object for page NO.  |
| int | **[GetPageCount](com.radaee.pdf.Document#function-getpagecount)**()<br>get pages count.  |
| float | **[GetPageWidth](com.radaee.pdf.Document#function-getpagewidth)**(int pageno)<br>get page width by page NO.  |
| float | **[GetPageHeight](com.radaee.pdf.Document#function-getpageheight)**(int pageno)<br>get page height by page NO.  |
| String | **[GetPageLabel](com.radaee.pdf.Document#function-getpagelabel)**(int pageno)<br>get label of page  |
| float[] | **[GetPagesMaxSize](com.radaee.pdf.Document#function-getpagesmaxsize)**()<br>get max width and max height of all pages.  |
| String | **[GetMeta](com.radaee.pdf.Document#function-getmeta)**(String tag)<br>get meta data of document.  |
| String | **[GetXMP](com.radaee.pdf.Document#function-getxmp)**()<br>get XMP string from document.  |
| boolean | **[SetXMP](com.radaee.pdf.Document#function-setxmp)**(String xmp)<br>set XMP string from document.  |
| byte[] | **[GetID](com.radaee.pdf.Document#function-getid)**(int index)<br>get id of document.  |
| boolean | **[SetMeta](com.radaee.pdf.Document#function-setmeta)**(String tag, String val)<br>set meta data for document.  |
| [Outline](com.radaee.pdf.Document.Outline) | **[GetOutlines](com.radaee.pdf.Document#function-getoutlines)**()<br>get first root outline item.  |
| boolean | **[CanSave](com.radaee.pdf.Document#function-cansave)**()<br>check if document can be modified or saved.  |
| boolean | **[Save](com.radaee.pdf.Document#function-save)**()<br>save the document.  |
| boolean | **[SaveAs](com.radaee.pdf.Document#function-saveas)**(String path, boolean rem_sec)<br>save as the document to another file.  |
| boolean | **[EncryptAs](com.radaee.pdf.Document#function-encryptas)**(String dst, String upswd, String opswd, int perm, int method, byte[] id)<br>encrypt document and save as the document to another file.  |
| boolean | **[IsEncrypted](com.radaee.pdf.Document#function-isencrypted)**()<br>check if document is encrypted.  |
| boolean | **[NewRootOutline](com.radaee.pdf.Document#function-newrootoutline)**(String label, int pageno, float top)<br>new a root outline to document, it insert first root outline to [Document](com.radaee.pdf.Document).  |
| [ImportContext](com.radaee.pdf.Document.ImportContext) | **[ImportStart](com.radaee.pdf.Document#function-importstart)**([Document](com.radaee.pdf.Document#function-document) src)<br>Start import operations, import page from src   a premium license is required for this method.  |
| [Page](com.radaee.pdf.Page) | **[NewPage](com.radaee.pdf.Document#function-newpage)**(int pageno, float w, float h)<br>insert a page to [Document](com.radaee.pdf.Document)   if pagheno >= page_count, it do same as append.  |
| boolean | **[RemovePage](com.radaee.pdf.Document#function-removepage)**(int pageno)<br>remove page by page NO.  |
| boolean | **[MovePage](com.radaee.pdf.Document#function-movepage)**(int pageno1, int pageno2)<br>move the page to other position.  |
| [DocFont](com.radaee.pdf.Document.DocFont) | **[NewFontCID](com.radaee.pdf.Document#function-newfontcid)**(String font_name, int style)<br>create a font object, used to write texts.  |
| [DocGState](com.radaee.pdf.Document.DocGState) | **[NewGState](com.radaee.pdf.Document#function-newgstate)**()<br>create a ExtGraphicState object, used to set alpha values.  |
| [DocImage](com.radaee.pdf.Document.DocImage) | **[NewImage](com.radaee.pdf.Document#function-newimage)**(Bitmap bmp, boolean has_alpha)<br>create an image from Bitmap object.  |
| [DocImage](com.radaee.pdf.Document.DocImage) | **[NewImage](com.radaee.pdf.Document#function-newimage)**(Bitmap bmp, int matte)<br>create an image from Bitmap object.  |
| [DocImage](com.radaee.pdf.Document.DocImage) | **[NewImageJPEG](com.radaee.pdf.Document#function-newimagejpeg)**(String path)<br>create an image from JPEG/JPG file.  |
| [DocImage](com.radaee.pdf.Document.DocImage) | **[NewImageByMem](com.radaee.pdf.Document#function-newimagebymem)**(byte[] data, int len)<br>create an image from JPEG/JPG byte array.  |
| [DocImage](com.radaee.pdf.Document.DocImage) | **[NewImageJPX](com.radaee.pdf.Document#function-newimagejpx)**(String path)<br>create an image from JPX/JPEG 2k file.  |
| [DocForm](com.radaee.pdf.Document.DocForm) | **[NewForm](com.radaee.pdf.Document#function-newform)**()<br>new a form from [Document](com.radaee.pdf.Document) level.  |
| boolean | **[ChangePageRect](com.radaee.pdf.Document#function-changepagerect)**(int pageno, float dl, float dt, float dr, float db)<br>change page rect.  |
| boolean | **[SetPageRotate](com.radaee.pdf.Document#function-setpagerotate)**(int pageno, int degree)<br>set page rotate.  |
| int | **[VerifySign](com.radaee.pdf.Document#function-verifysign)**([Sign](com.radaee.pdf.Sign) sign)<br>verify the signature   a premium license is required for this method.  |
| long | **[CreateVNPage](com.radaee.pdf.Document#function-createvnpage)**(int pageno, int cw, int ch, Bitmap.Config format) |
| void | **[SetOpenFlag](com.radaee.pdf.Document#function-setopenflag)**(int flag)<br>a static method set open flag.  |
| void | **[BundleSave](com.radaee.pdf.Document#function-bundlesave)**(Bundle bundle, [Document](com.radaee.pdf.Document#function-document) doc) |
| [Document](com.radaee.pdf.Document#function-document) | **[BundleRestore](com.radaee.pdf.Document#function-bundlerestore)**(Bundle bundle) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.pdf.Document#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand_val](com.radaee.pdf.Document#variable-hand-val)**  |

## Detailed Description

```java
public class com.radaee.pdf.Document;
```

class for PDF [Document](). 

**Author**: Radaee 

**Version**: 1.1O 
## Public Functions Documentation

### function Advance_GetObj

```java
public Obj Advance_GetObj(
    Ref ref
)
```

advanced function to get object from [Document](com.radaee.pdf.Document) to edit. 

**Parameters**: 

  * **ref** PDF cross reference ID, which got from:
[Advance_NewIndirectObj()](com.radaee.pdf.Document#function-advance-newindirectobj)

 Advance_GetCatalog()

 Advance_GetPage()
[Advance_NewFlateStream()](com.radaee.pdf.Document#function-advance-newflatestream)
[Advance_NewRawStream()](com.radaee.pdf.Document#function-advance-newrawstream)


**Return**: PDF Object or null. 



 this method require premium license.


### function Advance_NewIndirectObj

```java
public Ref Advance_NewIndirectObj()
```

advanced function to create an empty indirect object to edit. 

**Return**: PDF cross reference to new object, using Advance_GetObj to get Object data. 



 this method require premium license.


### function Advance_NewIndirectAndCopyObj

```java
public Ref Advance_NewIndirectAndCopyObj(
    Obj obj
)
```

advanced function to create an indirect object, and then copy source object to this indirect object. 

**Parameters**: 

  * **obj** source object to be copied. 


**Return**: PDF cross reference to new object, using Advance_GetObj to get Object data. 



 this method require premium license.


### function Advance_NewFlateStream

```java
public Ref Advance_NewFlateStream(
    byte[] source
)
```

advanced function to create a stream using zflate compression(zlib). 

**Parameters**: 

  * **source** 


**Return**: PDF cross reference to new object, using Advance_GetObj to get Object data. 



 stream byte contents can't modified, once created.

 the byte contents shall auto compress and encrypt by native library.

 this method require premium license, and need [Document.SetCache()](com.radaee.pdf.Document#function-setcache) invoked.


### function Advance_NewRawStream

```java
public Ref Advance_NewRawStream(
    byte[] source
)
```

advanced function to create a stream using raw data. 

**Parameters**: 

  * **source** 


**Return**: PDF cross reference to new object, using Advance_GetObj to get Object data. 



 if u pass compressed data to this method, u shall modify dictionary of this stream.

 like "Filter" and other item from dictionary.

 the byte contents shall auto encrypt by native library, if document if encrypted.

 this method require premium license, and need [Document.SetCache()](com.radaee.pdf.Document#function-setcache) invoked.


### function Advance_GetRef

```java
public Ref Advance_GetRef()
```

advanced function to get reference of catalog object(root object of PDF). 

**Return**: PDF cross reference to new object, using Advance_GetObj to get Object data. 



 this method require premium license.


### function Advance_Reload

```java
public void Advance_Reload()
```

advanced function to reload document objects. 



 this method require premium license.

 all pages object return from [Document.GetPage()](com.radaee.pdf.Document#function-getpage) shall not available, after this method invoked. 


### function Document

```java
public Document()
```


### function Document

```java
public Document(
    long hand
)
```

inner function. 

**Parameters**: 

  * **hand** 


### function IsOpened

```java
public boolean IsOpened()
```

check if opened. 

**Return**: true or false. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.IsOpened](com.radaee.pdf.SuperDoc#function-isopened)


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.Create](com.radaee.pdf.SuperDoc#function-create)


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.CreateForStream](com.radaee.pdf.SuperDoc#function-createforstream)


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.SetCache](com.radaee.pdf.SuperDoc#function-setcache)




 a professional or premium license is required for this method. 


### function SetFontDel

```java
public void SetFontDel(
    PDFFontDelegate del
)
```

set font delegate to PDF. 

**Parameters**: 

  * **del** delegate for font mapping, or null to remove delegate. 


**Reimplemented by**: [com.radaee.pdf.SuperDoc.SetFontDel](com.radaee.pdf.SuperDoc#function-setfontdel)




 a professional or premium license is required for this method. 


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.Open](com.radaee.pdf.SuperDoc#function-open)




 first time, SDK try password as user password, and then try password as owner password. 


### function Open

```java
public int Open(
    String path,
    String cert_file,
    String password
)
```

open PDF, and decrypt PDF using public-key. 

**Parameters**: 

  * **path** PDF file path 
  * **cert_file** a cert file like .p12 or .pfx file, DER encoded cert file. 
  * **password** password to open cert file. 


**Return**: same as password version. 



 this feature only enabled on signed feature version. which native libs has bigger size. 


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.OpenMem](com.radaee.pdf.SuperDoc#function-openmem)


first time, SDK try password as user password, and then try password as owner password. 


### function OpenMem

```java
public int OpenMem(
    byte[] data,
    String cert_file,
    String password
)
```

open PDF, and decrypt PDF using public-key. 

**Parameters**: 

  * **data** data for whole PDF file in byte array. developers should retain array data, till document closed. 
  * **cert_file** a cert file like .p12 or .pfx file, DER encoded cert file. 
  * **password** password to open cert file. 


**Return**: same as password version. 



 this feature only enabled on signed feature version. which native libs has bigger size. 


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.OpenStream](com.radaee.pdf.SuperDoc#function-openstream)


first time, SDK try password as user password, and then try password as owner password. 


### function OpenStream

```java
public int OpenStream(
    PDFStream stream,
    String cert_file,
    String password
)
```


### function RunJS

```java
public boolean RunJS(
    String js,
    PDFJSDelegate del
)
```

run javascript, NOTICE:considering some complex js, this method is not thread-safe. 

**Parameters**: 

  * **js** javascript string, can't be null. 
  * **del** delegate for javascript running, can't be null. 


**Return**: if js or del is null, or no premium license actived, return false.

 if success running, return true.

 otherwise, an exception shall throw to java. 



 this method require premium license, it always return false if using other license type. 


### function GetEmbedFilesCount

```java
public int GetEmbedFilesCount()
```

get embed files count, for document level. 

**Return**: count 



 this method require premium license, it always return 0 if using other license type. 


### function GetEmbedFileName

```java
public String GetEmbedFileName(
    int index
)
```

get name of embed file. 

**Parameters**: 

  * **index** range in [0, [GetEmbedFilesCount()](com.radaee.pdf.Document#function-getembedfilescount)) 


**Return**: name of embed file 

### function GetEmbedFileDesc

```java
public String GetEmbedFileDesc(
    int index
)
```

get Description of embed file. 

**Parameters**: 

  * **index** range in [0, [GetEmbedFilesCount()](com.radaee.pdf.Document#function-getembedfilescount)) 


**Return**: Description of embed file 

### function GetEmbedFileData

```java
public boolean GetEmbedFileData(
    int index,
    String save_path
)
```

get embed file data, and save to save_path 

**Parameters**: 

  * **index** range in [0, [GetEmbedFilesCount()](com.radaee.pdf.Document#function-getembedfilescount)) 
  * **save_path** absolute path to save embed file. 


**Return**: true or false. 

### function GetJSCount

```java
public int GetJSCount()
```

get java script count, for document level. 

**Return**: count 



 this method require premium license, it always return 0 if using other license type. 


### function GetJSName

```java
public String GetJSName(
    int index
)
```

get name of javascript. 

**Parameters**: 

  * **index** range in [0, [GetJSCount()](com.radaee.pdf.Document#function-getjscount))g 


**Return**: name of javascript 

### function GetJS

```java
public String GetJS(
    int index
)
```

get javascript. 

**Parameters**: 

  * **index** range in [0, [GetJSCount()](com.radaee.pdf.Document#function-getjscount)) 


**Return**: javascript string 

### function GetPermission

```java
public int GetPermission()
```

get permission of PDF, this value defined in PDF reference 1.7   mostly, it means the permission from encryption. 

**Return**: permission flags 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.GetPermission](com.radaee.pdf.SuperDoc#function-getpermission)




 this method require a professional or premium license. bit 1-2 reserved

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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.GetPerm](com.radaee.pdf.SuperDoc#function-getperm)




 mostly, it means the permission from signature.

 this method require a professional or premium license. 


### function ExportForm

```java
public String ExportForm()
```

export form data as xml string. 

**Return**: xml string or null. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.ExportForm](com.radaee.pdf.SuperDoc#function-exportform)




 this method require premium license. 


### function Close

```java
public void Close()
```

close the document. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.Close](com.radaee.pdf.SuperDoc#function-close)


### function GetLinearizedStatus

```java
public int GetLinearizedStatus()
```

get linearizied status. 

**Return**: 0: linearized header not loaded or no linearized header.(if setOpenFlag(0); cause always return 0)

 1: there is linearized header, but linearized entry checked as failed.

 2: there is linearized header, linearized entry checked succeeded, but hint table is damaged.


1. linearized header loaded succeeded. 

### function GetPage0

```java
public Page GetPage0()
```

fast get first page, used in first page thumbnail generating. 

**Return**: [Page](com.radaee.pdf.Page) object or null. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.GetPage0](com.radaee.pdf.SuperDoc#function-getpage0)




 do not use this method for other purpose. 


### function GetPage

```java
public Page GetPage(
    int pageno
)
```

get a [Page]() object for page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, [GetPageCount()](com.radaee.pdf.Document#function-getpagecount)-1] 


**Return**: [Page](com.radaee.pdf.Page) object or null. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.GetPage](com.radaee.pdf.SuperDoc#function-getpage)


### function GetPageCount

```java
public int GetPageCount()
```

get pages count. 

**Return**: pages count. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.GetPageCount](com.radaee.pdf.SuperDoc#function-getpagecount)


### function GetPageWidth

```java
public float GetPageWidth(
    int pageno
)
```

get page width by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, [GetPageCount()](com.radaee.pdf.Document#function-getpagecount)-1] 


**Return**: width value. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.GetPageWidth](com.radaee.pdf.SuperDoc#function-getpagewidth)


### function GetPageHeight

```java
public float GetPageHeight(
    int pageno
)
```

get page height by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, [GetPageCount()](com.radaee.pdf.Document#function-getpagecount)-1] 


**Return**: height value. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.GetPageHeight](com.radaee.pdf.SuperDoc#function-getpageheight)


### function GetPageLabel

```java
public String GetPageLabel(
    int pageno
)
```

get label of page 

**Parameters**: 

  * **pageno** 0 based page index number 


**Return**: json string or pure text. for json: name is style name of number.

 for example:

 {"D":2} is "2"

 {"R":3} is "III"

 {"r":4} is "iv"

 {"A":5} is "E"

 {"a":6} is "f"

 for pure text: the text is the label. 

### function GetPagesMaxSize

```java
public float[] GetPagesMaxSize()
```

get max width and max height of all pages. 

**Return**: 2 elements container width and height values, or null if failed. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.GetPagesMaxSize](com.radaee.pdf.SuperDoc#function-getpagesmaxsize)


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.GetMeta](com.radaee.pdf.SuperDoc#function-getmeta)


### function GetXMP

```java
public String GetXMP()
```

get XMP string from document. 

**Return**: null or XML string. 

### function SetXMP

```java
public boolean SetXMP(
    String xmp
)
```

set XMP string from document. 

**Parameters**: 

  * **xmp** xmp string to set. 


**Return**: true or false. 



 this method require premium license. 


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.GetID](com.radaee.pdf.SuperDoc#function-getid)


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.SetMeta](com.radaee.pdf.SuperDoc#function-setmeta)




 this method valid only in premium version. 


### function GetOutlines

```java
public Outline GetOutlines()
```

get first root outline item. 

**Return**: handle value of first root outline item. or null if no outlines.

**Reimplemented by**: [com.radaee.pdf.SuperDoc.GetOutlines](com.radaee.pdf.SuperDoc#function-getoutlines)


### function CanSave

```java
public boolean CanSave()
```

check if document can be modified or saved. 

**Return**: true or false. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.CanSave](com.radaee.pdf.SuperDoc#function-cansave)




 this always return false, if no license actived. 


### function Save

```java
public boolean Save()
```

save the document. 

**Return**: true or false 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.Save](com.radaee.pdf.SuperDoc#function-save)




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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.SaveAs](com.radaee.pdf.SuperDoc#function-saveas)




 this method require a professional or premium license. 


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
  * **perm** permission to set, same as [GetPermission()](com.radaee.pdf.Document#function-getpermission) method.

 bit 1-2 reserved

 bit 3(0x4) print

 bit 4(0x8) modify

 bit 5(0x10) extract text or image

 others: see PDF reference 
  * **method** set 3 means using AES 256bits encrypt(Acrobat X), V=5 and R = 6 mode, others AES with V=4 and R=4 mode. 
  * **id** must be 32 bytes for file ID. it is divided to 2 array in native library, as each 16 bytes. 


**Return**: true or false. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.EncryptAs](com.radaee.pdf.SuperDoc#function-encryptas)




 this method require premium license. 


### function IsEncrypted

```java
public boolean IsEncrypted()
```

check if document is encrypted. 

**Return**: true or false. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.IsEncrypted](com.radaee.pdf.SuperDoc#function-isencrypted)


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.NewRootOutline](com.radaee.pdf.SuperDoc#function-newrootoutline)




 the old first root outline, shall be next of this outline. 


### function ImportStart

```java
public ImportContext ImportStart(
    Document src
)
```

Start import operations, import page from src   a premium license is required for this method. 

**Parameters**: 

  * **src** source [Document](com.radaee.pdf.Document) object that opened. 


**Return**: a context object used in ImportPage. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.ImportStart](com.radaee.pdf.SuperDoc#function-importstart)




 you shall maintenance the source [Document](com.radaee.pdf.Document) object until all pages are imported and [ImportContext.Destroy()](com.radaee.pdf.Document.ImportContext#function-destroy) invoked. 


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.NewPage](com.radaee.pdf.SuperDoc#function-newpage)




 otherwise, insert to pageno.

 a premium license is required for this method. 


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.RemovePage](com.radaee.pdf.SuperDoc#function-removepage)




 a premium license is required for this method. 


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.MovePage](com.radaee.pdf.SuperDoc#function-movepage)




 a premium license is required for this method. 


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.NewFontCID](com.radaee.pdf.SuperDoc#function-newfontcid)




 a premium license is required for this method. 


### function NewGState

```java
public DocGState NewGState()
```

create a ExtGraphicState object, used to set alpha values. 

**Return**: [DocGState](com.radaee.pdf.Document.DocGState) object or null. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.NewGState](com.radaee.pdf.SuperDoc#function-newgstate)




 a premium license is required for this method. 


### function NewImage

```java
public DocImage NewImage(
    Bitmap bmp,
    boolean has_alpha
)
```

create an image from Bitmap object. 

**Parameters**: 

  * **bmp** Bitmap object in ARGB_8888/ARGB_4444/RGB_565 format. 
  * **has_alpha** generate alpha channel information? 


**Return**: [DocImage](com.radaee.pdf.Document.DocImage) object or null. 

**Reimplemented by**: [com.radaee.pdf.SuperDoc.NewImage](com.radaee.pdf.SuperDoc#function-newimage)


### function NewImage

```java
public DocImage NewImage(
    Bitmap bmp,
    int matte
)
```

create an image from Bitmap object. 

**Parameters**: 

  * **bmp** Bitmap object in ARGB_8888/ARGB_4444 format 
  * **matte** matte value. 


**Return**: [DocImage](com.radaee.pdf.Document.DocImage) object or null. 



 this method will generate an image with alpha channel. 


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.NewImageJPEG](com.radaee.pdf.SuperDoc#function-newimagejpeg)




 supported image color space:
&ndash;GRAY
&ndash;RGB
&ndash;CMYK


### function NewImageByMem

```java
public DocImage NewImageByMem(
    byte[] data,
    int len
)
```

create an image from JPEG/JPG byte array. 

**Parameters**: 

  * **data** byte array include whole jpg file. 
  * **len** byte length of data. 


**Return**: [DocImage](com.radaee.pdf.Document.DocImage) object or null. 



 supported image color space:
&ndash;GRAY
&ndash;RGB
&ndash;CMYK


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.NewImageJPX](com.radaee.pdf.SuperDoc#function-newimagejpx)


### function NewForm

```java
public DocForm NewForm()
```

new a form from [Document](com.radaee.pdf.Document) level. 

**Return**: [DocForm](com.radaee.pdf.Document.DocForm) object or null. 

this method require [SetCache()](com.radaee.pdf.Document#function-setcache) invoked. 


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.ChangePageRect](com.radaee.pdf.SuperDoc#function-changepagerect)




 a premium license is required for this method. 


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

**Reimplemented by**: [com.radaee.pdf.SuperDoc.SetPageRotate](com.radaee.pdf.SuperDoc#function-setpagerotate)




 a premium license is required for this method. 


### function VerifySign

```java
public int VerifySign(
    Sign sign
)
```

verify the signature   a premium license is required for this method. 

**Parameters**: 

  * **sign** signature object from Annotation.GetSign() 


**Return**: 0 if verify OK, others are error. 

### function CreateVNPage

```java
public long CreateVNPage(
    int pageno,
    int cw,
    int ch,
    Bitmap.Config format
)
```


**Reimplemented by**: [com.radaee.pdf.SuperDoc.CreateVNPage](com.radaee.pdf.SuperDoc#function-createvnpage)


### function SetOpenFlag

```java
public static void SetOpenFlag(
    int flag
)
```

a static method set open flag. 

**Parameters**: 

  * **flag** (flag&1) : load linearzied hint table.

 (flag&2) : if bit set, mean all pages considered as same size, and SDK will only read first page object in open time, and set all pages size same to first page.

 (flag&2) only works when (flag&1) is set. 




 the flag is a global setting, which effect all Document.OpenXXX() methods. 


### function BundleSave

```java
public static void BundleSave(
    Bundle bundle,
    Document doc
)
```


### function BundleRestore

```java
public static Document BundleRestore(
    Bundle bundle
)
```


## Protected Functions Documentation

### function finalize

```java
protected void finalize()
```


**Reimplemented by**: [com.radaee.pdf.SuperDoc.finalize](com.radaee.pdf.SuperDoc#function-finalize)


## Protected Attributes Documentation

### variable hand_val

```java
long hand_val = 0;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
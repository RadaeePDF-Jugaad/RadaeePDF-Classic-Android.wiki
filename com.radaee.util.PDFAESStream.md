---
title: com.radaee.util.PDFAESStream
summary: class both support read and write for AES encryption 

---

# com.radaee.util.PDFAESStream



class both support read and write for AES encryption  [More...](#detailed-description)

Inherits from [com.radaee.pdf.Document.PDFStream](com.radaee.pdf.Document.PDFStream)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| boolean | **[open](com.radaee.util.PDFAESStream#function-open)**(String path, byte[] key)<br>open or create a AES file stream.  |
| void | **[close](com.radaee.util.PDFAESStream#function-close)**()<br>free memory and resource used.  |
| boolean | **[writeable](com.radaee.util.PDFAESStream#function-writeable)**()<br>check whether the stream is writable  |
| int | **[get_size](com.radaee.util.PDFAESStream#function-get-size)**()<br>get stream length.  |
| int | **[read](com.radaee.util.PDFAESStream#function-read)**(byte[] data)<br>read data from stream  |
| int | **[write](com.radaee.util.PDFAESStream#function-write)**(byte[] data)<br>write data to stream  |
| void | **[seek](com.radaee.util.PDFAESStream#function-seek)**(int pos)<br>seek to position  |
| int | **[tell](com.radaee.util.PDFAESStream#function-tell)**()<br>tell current position  |
| boolean | **[save](com.radaee.util.PDFAESStream#function-save)**(OutputStream dst)<br>save to java OutputStream in thread safe mode.  |
| boolean | **[ImportFromFile](com.radaee.util.PDFAESStream#function-importfromfile)**(String path)<br>clear all datas, and import PDF file, then save it as encrypted PDF file.  |
| boolean | **[ImportFromBuf](com.radaee.util.PDFAESStream#function-importfrombuf)**(byte[] data) |
| boolean | **[ExportToFile](com.radaee.util.PDFAESStream#function-exporttofile)**(String path) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.util.PDFAESStream#function-finalize)**() |

## Detailed Description

```java
public class com.radaee.util.PDFAESStream;
```

class both support read and write for AES encryption 

**Author**: radaee 
## Public Functions Documentation

### function open

```java
public boolean open(
    String path,
    byte[] key
)
```

open or create a AES file stream. 

**Parameters**: 

  * **path** file path to open or create 
  * **key** 16 bytes array for key. 


**Return**: true or false. 

### function close

```java
public void close()
```

free memory and resource used. 

### function writeable

```java
public boolean writeable()
```

check whether the stream is writable 

**Return**: true or false 

**Reimplements**: [com.radaee.pdf.Document.PDFStream.writeable](com.radaee.pdf.Document.PDFStream#function-writeable)


### function get_size

```java
public int get_size()
```

get stream length. 

**Return**: 

**Reimplements**: [com.radaee.pdf.Document.PDFStream.get_size](com.radaee.pdf.Document.PDFStream#function-get-size)


### function read

```java
public int read(
    byte[] data
)
```

read data from stream 

**Parameters**: 

  * **data** output values. 


**Return**: bytes read 

**Reimplements**: [com.radaee.pdf.Document.PDFStream.read](com.radaee.pdf.Document.PDFStream#function-read)


### function write

```java
public int write(
    byte[] data
)
```

write data to stream 

**Parameters**: 

  * **data** data to write 


**Return**: bytes written 

**Reimplements**: [com.radaee.pdf.Document.PDFStream.write](com.radaee.pdf.Document.PDFStream#function-write)


### function seek

```java
public void seek(
    int pos
)
```

seek to position 

**Parameters**: 

  * **pos** position from begin of the stream 


**Reimplements**: [com.radaee.pdf.Document.PDFStream.seek](com.radaee.pdf.Document.PDFStream#function-seek)


### function tell

```java
public int tell()
```

tell current position 

**Return**: position from begin of the stream 

**Reimplements**: [com.radaee.pdf.Document.PDFStream.tell](com.radaee.pdf.Document.PDFStream#function-tell)


### function save

```java
public boolean save(
    OutputStream dst
)
```

save to java OutputStream in thread safe mode. 

**Parameters**: 

  * **dst** OutputStream object 


**Return**: true or false. 

**Reimplements**: [com.radaee.pdf.Document.PDFStream.save](com.radaee.pdf.Document.PDFStream#function-save)


### function ImportFromFile

```java
public boolean ImportFromFile(
    String path
)
```

clear all datas, and import PDF file, then save it as encrypted PDF file. 

**Parameters**: 

  * **path** PDF file to encrypt. 


**Return**: true or false. 

### function ImportFromBuf

```java
public boolean ImportFromBuf(
    byte[] data
)
```


### function ExportToFile

```java
public boolean ExportToFile(
    String path
)
```


## Protected Functions Documentation

### function finalize

```java
protected void finalize()
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
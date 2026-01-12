---
title: com.radaee.util.PDFHttpStream
summary: a class for HttpURLConnection. 

---

# com.radaee.util.PDFHttpStream



a class for HttpURLConnection.  [More...](#detailed-description)

Inherits from [com.radaee.pdf.Document.PDFStream](com.radaee.pdf.Document.PDFStream)

## Protected Classes

|                | Name           |
| -------------- | -------------- |
| class | **[HttpDownloadThread](com.radaee.util.PDFHttpStream.HttpDownloadThread)**  |
| class | **[HttpThread](com.radaee.util.PDFHttpStream.HttpThread)** <br>Inner class.  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| boolean | **[open](com.radaee.util.PDFHttpStream#function-open)**(String url)<br>open an url as stream  |
| void | **[close](com.radaee.util.PDFHttpStream#function-close)**()<br>free resources.  |
| boolean | **[writeable](com.radaee.util.PDFHttpStream#function-writeable)**()<br>check whether the stream is writable  |
| int | **[get_size](com.radaee.util.PDFHttpStream#function-get-size)**()<br>get stream length.  |
| int | **[read](com.radaee.util.PDFHttpStream#function-read)**(byte[] data)<br>read data from stream  |
| int | **[write](com.radaee.util.PDFHttpStream#function-write)**(byte[] data)<br>write data to stream  |
| void | **[seek](com.radaee.util.PDFHttpStream#function-seek)**(int pos)<br>seek to position  |
| int | **[tell](com.radaee.util.PDFHttpStream#function-tell)**()<br>tell current position  |
| boolean | **[save](com.radaee.util.PDFHttpStream#function-save)**(OutputStream dst)<br>save to java OutputStream in thread safe mode.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.util.PDFHttpStream#function-finalize)**() |

## Detailed Description

```java
public class com.radaee.util.PDFHttpStream;
```

a class for HttpURLConnection. 

**Author**: radaee 



 the class read PDF file in remote way, this class not support write back to server.

 the server must support Http header "Range" for request, and "content-length" for response.

 and this class need Internet access right to run. 

## Public Functions Documentation

### function open

```java
public boolean open(
    String url
)
```

open an url as stream 

**Parameters**: 

  * **url** url address. 


**Return**: true or false. 

### function close

```java
public void close()
```

free resources. 



 this method is needed when APP close the PDF. 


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


## Protected Functions Documentation

### function finalize

```java
protected void finalize()
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
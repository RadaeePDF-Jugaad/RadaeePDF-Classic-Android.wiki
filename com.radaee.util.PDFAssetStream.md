---
title: com.radaee.util.PDFAssetStream
summary: Asset stream, an implement class for PDFStream, which used in Document.OpenStream. 

---

# com.radaee.util.PDFAssetStream



Asset stream, an implement class for [PDFStream](com.radaee.pdf.Document.PDFStream), which used in [Document.OpenStream](com.radaee.pdf.Document#function-openstream).  [More...](#detailed-description)

Inherits from [com.radaee.pdf.Document.PDFStream](com.radaee.pdf.Document.PDFStream)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| boolean | **[open](com.radaee.util.PDFAssetStream#function-open)**(AssetManager assets, String symbol) |
| void | **[close](com.radaee.util.PDFAssetStream#function-close)**() |
| boolean | **[writeable](com.radaee.util.PDFAssetStream#function-writeable)**()<br>check whether the stream is writable  |
| int | **[get_size](com.radaee.util.PDFAssetStream#function-get-size)**()<br>get stream length.  |
| int | **[read](com.radaee.util.PDFAssetStream#function-read)**(byte[] data)<br>read data from stream  |
| int | **[write](com.radaee.util.PDFAssetStream#function-write)**(byte[] data)<br>write data to stream  |
| void | **[seek](com.radaee.util.PDFAssetStream#function-seek)**(int pos)<br>seek to position  |
| int | **[tell](com.radaee.util.PDFAssetStream#function-tell)**()<br>tell current position  |
| boolean | **[save](com.radaee.util.PDFAssetStream#function-save)**(OutputStream dst)<br>save to java OutputStream in thread safe mode.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.util.PDFAssetStream#function-finalize)**() |

## Detailed Description

```java
public class com.radaee.util.PDFAssetStream;
```

Asset stream, an implement class for [PDFStream](com.radaee.pdf.Document.PDFStream), which used in [Document.OpenStream](com.radaee.pdf.Document#function-openstream). 

**Author**: radaee 
## Public Functions Documentation

### function open

```java
public boolean open(
    AssetManager assets,
    String symbol
)
```


### function close

```java
public void close()
```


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
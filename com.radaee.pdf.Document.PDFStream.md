---
title: com.radaee.pdf.Document.PDFStream

---

# com.radaee.pdf.Document.PDFStream





Inherited by [com.radaee.util.PDFAESStream](com.radaee.util.PDFAESStream), [com.radaee.util.PDFAssetStream](com.radaee.util.PDFAssetStream), [com.radaee.util.PDFFileStream](com.radaee.util.PDFFileStream), [com.radaee.util.PDFHttpStream](com.radaee.util.PDFHttpStream), [com.radaee.util.PDFMemStream](com.radaee.util.PDFMemStream)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| boolean | **[writeable](com.radaee.pdf.Document.PDFStream#function-writeable)**()<br>check whether the stream is writable  |
| int | **[get_size](com.radaee.pdf.Document.PDFStream#function-get-size)**()<br>get stream length.  |
| int | **[read](com.radaee.pdf.Document.PDFStream#function-read)**(byte[] data)<br>read data from stream  |
| int | **[write](com.radaee.pdf.Document.PDFStream#function-write)**(byte[] data)<br>write data to stream  |
| void | **[seek](com.radaee.pdf.Document.PDFStream#function-seek)**(int pos)<br>seek to position  |
| int | **[tell](com.radaee.pdf.Document.PDFStream#function-tell)**()<br>tell current position  |
| boolean | **[save](com.radaee.pdf.Document.PDFStream#function-save)**(OutputStream dst)<br>save to java OutputStream in thread safe mode.  |

## Public Functions Documentation

### function writeable

```java
public boolean writeable()
```

check whether the stream is writable 

**Return**: true or false 

**Reimplemented by**: [com.radaee.util.PDFAESStream.writeable](com.radaee.util.PDFAESStream#function-writeable), [com.radaee.util.PDFAssetStream.writeable](com.radaee.util.PDFAssetStream#function-writeable), [com.radaee.util.PDFFileStream.writeable](com.radaee.util.PDFFileStream#function-writeable), [com.radaee.util.PDFHttpStream.writeable](com.radaee.util.PDFHttpStream#function-writeable), [com.radaee.util.PDFMemStream.writeable](com.radaee.util.PDFMemStream#function-writeable)


### function get_size

```java
public int get_size()
```

get stream length. 

**Return**: 

**Reimplemented by**: [com.radaee.util.PDFAESStream.get_size](com.radaee.util.PDFAESStream#function-get-size), [com.radaee.util.PDFAssetStream.get_size](com.radaee.util.PDFAssetStream#function-get-size), [com.radaee.util.PDFFileStream.get_size](com.radaee.util.PDFFileStream#function-get-size), [com.radaee.util.PDFHttpStream.get_size](com.radaee.util.PDFHttpStream#function-get-size), [com.radaee.util.PDFMemStream.get_size](com.radaee.util.PDFMemStream#function-get-size)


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

**Reimplemented by**: [com.radaee.util.PDFAESStream.read](com.radaee.util.PDFAESStream#function-read), [com.radaee.util.PDFAssetStream.read](com.radaee.util.PDFAssetStream#function-read), [com.radaee.util.PDFFileStream.read](com.radaee.util.PDFFileStream#function-read), [com.radaee.util.PDFHttpStream.read](com.radaee.util.PDFHttpStream#function-read), [com.radaee.util.PDFMemStream.read](com.radaee.util.PDFMemStream#function-read)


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

**Reimplemented by**: [com.radaee.util.PDFAESStream.write](com.radaee.util.PDFAESStream#function-write), [com.radaee.util.PDFAssetStream.write](com.radaee.util.PDFAssetStream#function-write), [com.radaee.util.PDFFileStream.write](com.radaee.util.PDFFileStream#function-write), [com.radaee.util.PDFHttpStream.write](com.radaee.util.PDFHttpStream#function-write), [com.radaee.util.PDFMemStream.write](com.radaee.util.PDFMemStream#function-write)


### function seek

```java
public void seek(
    int pos
)
```

seek to position 

**Parameters**: 

  * **pos** position from begin of the stream 


**Reimplemented by**: [com.radaee.util.PDFAESStream.seek](com.radaee.util.PDFAESStream#function-seek), [com.radaee.util.PDFAssetStream.seek](com.radaee.util.PDFAssetStream#function-seek), [com.radaee.util.PDFFileStream.seek](com.radaee.util.PDFFileStream#function-seek), [com.radaee.util.PDFHttpStream.seek](com.radaee.util.PDFHttpStream#function-seek), [com.radaee.util.PDFMemStream.seek](com.radaee.util.PDFMemStream#function-seek)


### function tell

```java
public int tell()
```

tell current position 

**Return**: position from begin of the stream 

**Reimplemented by**: [com.radaee.util.PDFAESStream.tell](com.radaee.util.PDFAESStream#function-tell), [com.radaee.util.PDFAssetStream.tell](com.radaee.util.PDFAssetStream#function-tell), [com.radaee.util.PDFFileStream.tell](com.radaee.util.PDFFileStream#function-tell), [com.radaee.util.PDFHttpStream.tell](com.radaee.util.PDFHttpStream#function-tell), [com.radaee.util.PDFMemStream.tell](com.radaee.util.PDFMemStream#function-tell)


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

**Reimplemented by**: [com.radaee.util.PDFAESStream.save](com.radaee.util.PDFAESStream#function-save), [com.radaee.util.PDFAssetStream.save](com.radaee.util.PDFAssetStream#function-save), [com.radaee.util.PDFFileStream.save](com.radaee.util.PDFFileStream#function-save), [com.radaee.util.PDFHttpStream.save](com.radaee.util.PDFHttpStream#function-save), [com.radaee.util.PDFMemStream.save](com.radaee.util.PDFMemStream#function-save)


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
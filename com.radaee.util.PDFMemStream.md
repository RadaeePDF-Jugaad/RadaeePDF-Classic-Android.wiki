---
title: com.radaee.util.PDFMemStream

---

# com.radaee.util.PDFMemStream





Inherits from [com.radaee.pdf.Document.PDFStream](com.radaee.pdf.Document.PDFStream)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFMemStream](com.radaee.util.PDFMemStream#function-pdfmemstream)**(byte[] init_data) |
| boolean | **[writeable](com.radaee.util.PDFMemStream#function-writeable)**()<br>check whether the stream is writable  |
| byte[] | **[get_data](com.radaee.util.PDFMemStream#function-get-data)**() |
| int | **[get_size](com.radaee.util.PDFMemStream#function-get-size)**()<br>get stream length.  |
| int | **[read](com.radaee.util.PDFMemStream#function-read)**(byte[] data)<br>read data from stream  |
| int | **[write](com.radaee.util.PDFMemStream#function-write)**(byte[] data)<br>write data to stream  |
| void | **[seek](com.radaee.util.PDFMemStream#function-seek)**(int pos)<br>seek to position  |
| int | **[tell](com.radaee.util.PDFMemStream#function-tell)**()<br>tell current position  |
| boolean | **[save](com.radaee.util.PDFMemStream#function-save)**(OutputStream dst)<br>save to java OutputStream in thread safe mode.  |

## Public Functions Documentation

### function PDFMemStream

```java
public PDFMemStream(
    byte[] init_data
)
```


### function writeable

```java
public boolean writeable()
```

check whether the stream is writable 

**Return**: true or false 

**Reimplements**: [com.radaee.pdf.Document.PDFStream.writeable](com.radaee.pdf.Document.PDFStream#function-writeable)


### function get_data

```java
public byte[] get_data()
```


**Return**: byte array for data

 do not use byte[].length to get size of stream, you shall invoke get_size method to get data length. 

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


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
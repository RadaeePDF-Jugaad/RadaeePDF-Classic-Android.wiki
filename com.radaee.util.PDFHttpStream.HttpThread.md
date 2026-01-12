---
title: com.radaee.util.PDFHttpStream.HttpThread
summary: Inner class. 

---

# com.radaee.util.PDFHttpStream.HttpThread



Inner class.  [More...](#detailed-description)

Inherits from Thread

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[start](com.radaee.util.PDFHttpStream.HttpThread#function-start)**() |
| void | **[run](com.radaee.util.PDFHttpStream.HttpThread#function-run)**() |
| int | **[get_size](com.radaee.util.PDFHttpStream.HttpThread#function-get-size)**([PDFHttpStream](com.radaee.util.PDFHttpStream) stream) |
| byte[] | **[read_range](com.radaee.util.PDFHttpStream.HttpThread#function-read-range)**([PDFHttpStream](com.radaee.util.PDFHttpStream) stream, int start, int len) |
| synchronized void | **[destroy](com.radaee.util.PDFHttpStream.HttpThread#function-destroy)**() |

## Detailed Description

```java
protected class com.radaee.util.PDFHttpStream.HttpThread;
```

Inner class. 



 developer should not use this. 

## Public Functions Documentation

### function start

```java
public void start()
```


### function run

```java
public void run()
```


### function get_size

```java
public int get_size(
    PDFHttpStream stream
)
```


### function read_range

```java
public byte[] read_range(
    PDFHttpStream stream,
    int start,
    int len
)
```


### function destroy

```java
public synchronized void destroy()
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
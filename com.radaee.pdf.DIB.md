---
title: com.radaee.pdf.DIB

---

# com.radaee.pdf.DIB





## Public Functions

|                | Name           |
| -------------- | -------------- |
| final boolean | **[IsEmpty](com.radaee.pdf.DIB#function-isempty)**() |
| final void | **[CreateOrResize](com.radaee.pdf.DIB#function-createorresize)**(int w, int h) |
| final void | **[DrawToDIB](com.radaee.pdf.DIB#function-drawtodib)**([DIB](com.radaee.pdf.DIB) dst, int x, int y) |
| final void | **[DrawToBmp](com.radaee.pdf.DIB#function-drawtobmp)**([BMP](com.radaee.pdf.BMP) bmp, int x, int y) |
| final void | **[MakeGray](com.radaee.pdf.DIB#function-makegray)**()<br>make [DIB](com.radaee.pdf.DIB) to gray.  |
| final void | **[DrawToBmp2](com.radaee.pdf.DIB#function-drawtobmp2)**([BMP](com.radaee.pdf.BMP) bmp, int x, int y, int w, int h)<br>draw dib to bmp, with scale  |
| final void | **[DrawRect](com.radaee.pdf.DIB#function-drawrect)**(int color, int x, int y, int width, int height, int mode) |
| int | **[GLGenTexture](com.radaee.pdf.DIB#function-glgentexture)**() |
| int | **[GLGenInvTex](com.radaee.pdf.DIB#function-glgeninvtex)**() |
| int | **[GetWidth](com.radaee.pdf.DIB#function-getwidth)**() |
| int | **[GetHeight](com.radaee.pdf.DIB#function-getheight)**() |
| final void | **[Free](com.radaee.pdf.DIB#function-free)**() |
| final boolean | **[SavePixs](com.radaee.pdf.DIB#function-savepixs)**(String path)<br>save pixels data to file.  |
| final boolean | **[RestorePixs](com.radaee.pdf.DIB#function-restorepixs)**(String path)<br>restore pixels data from file.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.pdf.DIB#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.DIB#variable-hand)**  |

## Public Functions Documentation

### function IsEmpty

```java
public final boolean IsEmpty()
```


### function CreateOrResize

```java
public final void CreateOrResize(
    int w,
    int h
)
```


### function DrawToDIB

```java
public final void DrawToDIB(
    DIB dst,
    int x,
    int y
)
```


### function DrawToBmp

```java
public final void DrawToBmp(
    BMP bmp,
    int x,
    int y
)
```


### function MakeGray

```java
public final void MakeGray()
```

make [DIB](com.radaee.pdf.DIB) to gray. 



 it not change pixel format, after this call invoked, pixels still are 32 bits.

 but pixels value changed to gray. 


### function DrawToBmp2

```java
public final void DrawToBmp2(
    BMP bmp,
    int x,
    int y,
    int w,
    int h
)
```

draw dib to bmp, with scale 

**Parameters**: 

  * **bmp** 
  * **x** 
  * **y** 
  * **w** 
  * **h** 


### function DrawRect

```java
public final void DrawRect(
    int color,
    int x,
    int y,
    int width,
    int height,
    int mode
)
```


### function GLGenTexture

```java
public int GLGenTexture()
```


### function GLGenInvTex

```java
public int GLGenInvTex()
```


### function GetWidth

```java
public int GetWidth()
```


### function GetHeight

```java
public int GetHeight()
```


### function Free

```java
public final void Free()
```


### function SavePixs

```java
public final boolean SavePixs(
    String path
)
```

save pixels data to file. 

**Parameters**: 

  * **path** path-name to the file. 


**Return**: true or false 

saved as RGBA_8888 format. 


### function RestorePixs

```java
public final boolean RestorePixs(
    String path
)
```

restore pixels data from file. 

**Parameters**: 

  * **path** path-name to the file 


**Return**: true or false. pixels format of pixels must match to [DIB](com.radaee.pdf.DIB) object, otherwise return false. 

must be RGBA_8888 format. 


## Protected Functions Documentation

### function finalize

```java
protected void finalize()
```


## Protected Attributes Documentation

### variable hand

```java
long hand = 0;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
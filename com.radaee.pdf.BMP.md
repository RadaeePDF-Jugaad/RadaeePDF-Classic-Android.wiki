---
title: com.radaee.pdf.BMP

---

# com.radaee.pdf.BMP





## Public Functions

|                | Name           |
| -------------- | -------------- |
| final void | **[Create](com.radaee.pdf.BMP#function-create)**(Bitmap bmp)<br>create [BMP](com.radaee.pdf.BMP) object for native using.  |
| final void | **[DrawToDIB](com.radaee.pdf.BMP#function-drawtodib)**([DIB](com.radaee.pdf.DIB) dib, int x, int y) |
| final void | **[DrawRect](com.radaee.pdf.BMP#function-drawrect)**(int color, int x, int y, int width, int height, int mode)<br>fill solid rectangle to bmp.  |
| final void | **[MulAlpha](com.radaee.pdf.BMP#function-mulalpha)**()<br>when display Bitmap object, adjust color value as: R = R * alpha / 255; G = G * alpha / 255; B = B * alpha / 255; for Bitmap all alpha is 0 or all alpha is 255, this method can be ignored to invoke.  |
| final void | **[Invert](com.radaee.pdf.BMP#function-invert)**() |
| final void | **[Free](com.radaee.pdf.BMP#function-free)**(Bitmap bmp) |
| final int | **[GetWidth](com.radaee.pdf.BMP#function-getwidth)**() |
| final int | **[GetHeight](com.radaee.pdf.BMP#function-getheight)**() |
| final boolean | **[SavePixs](com.radaee.pdf.BMP#function-savepixs)**(String path)<br>save pixels data to file.  |
| final boolean | **[RestorePixs](com.radaee.pdf.BMP#function-restorepixs)**(String path)<br>restore pixels data from file  |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.BMP#variable-hand)**  |

## Public Functions Documentation

### function Create

```java
public final void Create(
    Bitmap bmp
)
```

create [BMP](com.radaee.pdf.BMP) object for native using. 

**Parameters**: 

  * **bmp** format can be ARGB_8888/ARGB_4444/RGB_565 


### function DrawToDIB

```java
public final void DrawToDIB(
    DIB dib,
    int x,
    int y
)
```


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

fill solid rectangle to bmp. 

**Parameters**: 

  * **color** the color to fill, formatted: 0xAARRGGBB, AA: alpha value. 
  * **x** 
  * **y** 
  * **width** 
  * **height** 
  * **mode** 

 0: mix color by source pixels with alpha channel. 

 1: replace pixels. 


### function MulAlpha

```java
public final void MulAlpha()
```

when display Bitmap object, adjust color value as: R = R * alpha / 255; G = G * alpha / 255; B = B * alpha / 255; for Bitmap all alpha is 0 or all alpha is 255, this method can be ignored to invoke. 

Deprecated since 3.12beta2, after the enhancements in the color blending & transparency composing, no need to use MulAlpha 


### function Invert

```java
public final void Invert()
```


### function Free

```java
public final void Free(
    Bitmap bmp
)
```


### function GetWidth

```java
public final int GetWidth()
```


### function GetHeight

```java
public final int GetHeight()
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

### function RestorePixs

```java
public final boolean RestorePixs(
    String path
)
```

restore pixels data from file 

**Parameters**: 

  * **path** path-name to the file 


**Return**: true or false. width, height, and pixels format of bitmap must match to Bitmap object, otherwise return false. 

## Protected Attributes Documentation

### variable hand

```java
long hand = 0;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
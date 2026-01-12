---
title: com.radaee.pdf.Matrix
summary: class for PDF Matrix. 

---

# com.radaee.pdf.Matrix



class for PDF [Matrix]().  [More...](#detailed-description)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Matrix](com.radaee.pdf.Matrix#function-matrix)**(float xx, float yx, float xy, float yy, float x0, float y0)<br>constructor for full values.  |
| | **[Matrix](com.radaee.pdf.Matrix#function-matrix)**(float sx, float sy, float x0, float y0)<br>constructor for scaled values.  |
| final void | **[Invert](com.radaee.pdf.Matrix#function-invert)**() |
| final void | **[TransformPath](com.radaee.pdf.Matrix#function-transformpath)**([Path](com.radaee.pdf.Path) path) |
| final void | **[TransformInk](com.radaee.pdf.Matrix#function-transformink)**([Ink](com.radaee.pdf.Ink) ink) |
| final void | **[TransformRect](com.radaee.pdf.Matrix#function-transformrect)**(float[] rect) |
| final void | **[TransformPoint](com.radaee.pdf.Matrix#function-transformpoint)**(float[] point) |
| final void | **[Destroy](com.radaee.pdf.Matrix#function-destroy)**()<br>destroy and free memory.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[Matrix](com.radaee.pdf.Matrix#function-matrix)**(long handle) |
| void | **[finalize](com.radaee.pdf.Matrix#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.Matrix#variable-hand)**  |

## Detailed Description

```java
public class com.radaee.pdf.Matrix;
```

class for PDF [Matrix](). 

**Author**: Radaee 

**Version**: 1.1 
## Public Functions Documentation

### function Matrix

```java
public Matrix(
    float xx,
    float yx,
    float xy,
    float yy,
    float x0,
    float y0
)
```

constructor for full values. 

**Parameters**: 

  * **xx** 
  * **yx** 
  * **xy** 
  * **yy** 
  * **x0** offset add to x 
  * **y0** offset add to y 




 transform formula like:

 new_x = (xx * x + xy * y) + x0;

 new_y = (yx * x + yy * y) + y0;

 for composed with rotate and scale, values like:

 xx = scalex * cos(a);

 yx = scaley * sin(a);

 xy = scalex * sin(-a);

 yy = scaley * cos(-a);

 where a is rotate angle in radian.


### function Matrix

```java
public Matrix(
    float sx,
    float sy,
    float x0,
    float y0
)
```

constructor for scaled values. 

**Parameters**: 

  * **sx** 
  * **sy** 
  * **x0** offset add to x 
  * **y0** offset add to y 




 xx = sx;

 yx = 0;

 xy = 0;

 yx = sy;

 transform formula like:

 new_x = (sx * x) + x0;

 new_y = (sy * y) + y0;

 because PDF using math coordinate system. (0,0) at left-bottom

 and Bitmap is in screen coordinate. (0,0) at left-top

 so, [Matrix](com.radaee.pdf.Matrix) need to map y as inverted. and matrix mostly like:

 sx = scale, sy = -scale, x0 = 0, y0 = scale * page_height

 where page_height getting from Document.GetPageHeight(pageNo); 


### function Invert

```java
public final void Invert()
```


### function TransformPath

```java
public final void TransformPath(
    Path path
)
```


### function TransformInk

```java
public final void TransformInk(
    Ink ink
)
```


### function TransformRect

```java
public final void TransformRect(
    float[] rect
)
```


### function TransformPoint

```java
public final void TransformPoint(
    float[] point
)
```


### function Destroy

```java
public final void Destroy()
```

destroy and free memory. 

## Protected Functions Documentation

### function Matrix

```java
protected Matrix(
    long handle
)
```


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
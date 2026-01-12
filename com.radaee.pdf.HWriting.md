---
title: com.radaee.pdf.HWriting
summary: class for hand-writing ink. 

---

# com.radaee.pdf.HWriting



class for hand-writing ink.  [More...](#detailed-description)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[HWriting](com.radaee.pdf.HWriting#function-hwriting)**(int w, int h, float min_w, float max_w, int clr_r, int clr_g, int clr_b)<br>constructor for hand-writing.  |
| void | **[Destroy](com.radaee.pdf.HWriting#function-destroy)**()<br>destroy and free memory.  |
| void | **[OnDown](com.radaee.pdf.HWriting#function-ondown)**(float x, float y)<br>call when click down  |
| void | **[OnMove](com.radaee.pdf.HWriting#function-onmove)**(float x, float y)<br>call when moving  |
| void | **[OnUp](com.radaee.pdf.HWriting#function-onup)**(float x, float y)<br>call when click up  |
| void | **[OnDraw](com.radaee.pdf.HWriting#function-ondraw)**([BMP](com.radaee.pdf.BMP) bmp)<br>draw to locked bitmap handle.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.pdf.HWriting#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.HWriting#variable-hand)**  |

## Detailed Description

```java
public class com.radaee.pdf.HWriting;
```

class for hand-writing ink. 

**Author**: Radaee 

**Version**: 1.1 



 not same to [Ink](com.radaee.pdf.Ink) class, this class has max line width and min line width.

 so the line in [HWriting](com.radaee.pdf.HWriting) will not in same width. 

## Public Functions Documentation

### function HWriting

```java
public HWriting(
    int w,
    int h,
    float min_w,
    float max_w,
    int clr_r,
    int clr_g,
    int clr_b
)
```

constructor for hand-writing. 

**Parameters**: 

  * **w** width of cache. 
  * **h** height of cache. 
  * **min_w** min-width for ink width. 
  * **max_w** max-width for ink width. 
  * **clr_r** r values of ink color [0-255] 
  * **clr_g** g values of ink color [0-255] 
  * **clr_b** b values of ink color [0-255] 


### function Destroy

```java
public void Destroy()
```

destroy and free memory. 

### function OnDown

```java
public void OnDown(
    float x,
    float y
)
```

call when click down 

**Parameters**: 

  * **x** x value of point in this object. 
  * **y** y value of point in this object. 


### function OnMove

```java
public void OnMove(
    float x,
    float y
)
```

call when moving 

**Parameters**: 

  * **x** x value of point in this object. 
  * **y** y value of point in this object. 


### function OnUp

```java
public void OnUp(
    float x,
    float y
)
```

call when click up 

**Parameters**: 

  * **x** x value of point in this object. 
  * **y** y value of point in this object. 


### function OnDraw

```java
public void OnDraw(
    BMP bmp
)
```

draw to locked bitmap handle. 

**Parameters**: 

  * **bmpobtained** by Global.lockBitmap() 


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
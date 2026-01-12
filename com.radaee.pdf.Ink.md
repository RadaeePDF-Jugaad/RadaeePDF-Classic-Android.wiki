---
title: com.radaee.pdf.Ink
summary: class for ink. 

---

# com.radaee.pdf.Ink



class for ink.  [More...](#detailed-description)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Ink](com.radaee.pdf.Ink#function-ink)**(float line_w, int ink_color)<br>constructor for ink.  |
| final void | **[Destroy](com.radaee.pdf.Ink#function-destroy)**()<br>destroy and free memory.  |
| final void | **[OnDown](com.radaee.pdf.Ink#function-ondown)**(float x, float y)<br>call when click down  |
| final void | **[OnMove](com.radaee.pdf.Ink#function-onmove)**(float x, float y)<br>call when moving  |
| final void | **[OnUp](com.radaee.pdf.Ink#function-onup)**(float x, float y)<br>call when click up  |
| void | **[OnDraw](com.radaee.pdf.Ink#function-ondraw)**(Canvas canvas)<br>draw to canvas  |
| void | **[OnDraw](com.radaee.pdf.Ink#function-ondraw)**(Canvas canvas, float scrollx, float scrolly) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.pdf.Ink#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.Ink#variable-hand)**  |
| int | **[color](com.radaee.pdf.Ink#variable-color)**  |
| float | **[width](com.radaee.pdf.Ink#variable-width)**  |

## Detailed Description

```java
public class com.radaee.pdf.Ink;
```

class for ink. 

**Author**: radaee 
## Public Functions Documentation

### function Ink

```java
public Ink(
    float line_w,
    int ink_color
)
```

constructor for ink. 

**Parameters**: 

  * **line_w** width of line. 


### function Destroy

```java
public final void Destroy()
```

destroy and free memory. 

### function OnDown

```java
public final void OnDown(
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
public final void OnMove(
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
public final void OnUp(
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
    Canvas canvas
)
```

draw to canvas 

**Parameters**: 

  * **canvas** Canvas to draw 


### function OnDraw

```java
public void OnDraw(
    Canvas canvas,
    float scrollx,
    float scrolly
)
```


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


### variable color

```java
int color = 0;
```


### variable width

```java
float width = 0;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
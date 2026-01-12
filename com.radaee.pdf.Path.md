---
title: com.radaee.pdf.Path
summary: class for Path

---

# com.radaee.pdf.Path



class for [Path]() [More...](#detailed-description)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Path](com.radaee.pdf.Path#function-path)**() |
| final void | **[MoveTo](com.radaee.pdf.Path#function-moveto)**(float x, float y)<br>move to operation  |
| final void | **[LineTo](com.radaee.pdf.Path#function-lineto)**(float x, float y)<br>line to operation  |
| final void | **[CurveTo](com.radaee.pdf.Path#function-curveto)**(float x1, float y1, float x2, float y2, float x3, float y3) |
| final void | **[ClosePath](com.radaee.pdf.Path#function-closepath)**()<br>close a contour.  |
| final void | **[Destroy](com.radaee.pdf.Path#function-destroy)**()<br>free memory  |
| final int | **[GetNodeCount](com.radaee.pdf.Path#function-getnodecount)**() |
| final int | **[GetNode](com.radaee.pdf.Path#function-getnode)**(int index, float[] pt)<br>get each node  |
| void | **[OnDraw](com.radaee.pdf.Path#function-ondraw)**(Canvas canvas, float orgx, float orgy, Paint paint) |
| void | **[onDrawPoint](com.radaee.pdf.Path#function-ondrawpoint)**(Canvas canvas, float orgx, float orgy, int rad, Paint paint) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[Path](com.radaee.pdf.Path#function-path)**(long hand) |
| void | **[finalize](com.radaee.pdf.Path#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[m_hand](com.radaee.pdf.Path#variable-m-hand)**  |

## Detailed Description

```java
public class com.radaee.pdf.Path;
```

class for [Path]()

**Author**: radaee

 Examples: [Path](com.radaee.pdf.Path) path = new [Path()](com.radaee.pdf.Path#function-path);

 path.MoveTo(0, 0);

 path.LineTo(10, 10);

 path.CurveTo(100, 0, 100, 100, 30, 70);

 path.ClosePath();

 int cnt = path.GetNodeCount();

 int cur = 0;

 float point[] = new float[2];

 while( cur < cnt )

 {

 path.GetNode(cur, point);

 cur++;

 }
[Page](com.radaee.pdf.Page) page = m_doc.GetPage(0);

 page.ObjsStart();
[Matrix](com.radaee.pdf.Matrix) mat = new [Matrix](com.radaee.pdf.Matrix)( 1, 0, 0, -1, 0, m_doc.GetPageHeight(0) );

 page.AddAnnotGlyph(mat, path, 0xFF0000, true);

 page.Close();

 path.Destroy();
## Public Functions Documentation

### function Path

```java
public Path()
```


### function MoveTo

```java
public final void MoveTo(
    float x,
    float y
)
```

move to operation 

**Parameters**: 

  * **x** 
  * **y** 


### function LineTo

```java
public final void LineTo(
    float x,
    float y
)
```

line to operation 

**Parameters**: 

  * **x** 
  * **y** 


### function CurveTo

```java
public final void CurveTo(
    float x1,
    float y1,
    float x2,
    float y2,
    float x3,
    float y3
)
```


### function ClosePath

```java
public final void ClosePath()
```

close a contour. 

### function Destroy

```java
public final void Destroy()
```

free memory 

### function GetNodeCount

```java
public final int GetNodeCount()
```


### function GetNode

```java
public final int GetNode(
    int index,
    float[] pt
)
```

get each node 

**Parameters**: 

  * **index** range [0, [GetNodeCount()](com.radaee.pdf.Path#function-getnodecount) - 1] 
  * **pt** output value: 2 elements coordinate point 


**Return**: node type:

 0: move to

 1: line to

 3: curve to, index, index + 1, index + 2 are all data

 4: close operation

### function OnDraw

```java
public void OnDraw(
    Canvas canvas,
    float orgx,
    float orgy,
    Paint paint
)
```


### function onDrawPoint

```java
public void onDrawPoint(
    Canvas canvas,
    float orgx,
    float orgy,
    int rad,
    Paint paint
)
```


## Protected Functions Documentation

### function Path

```java
protected Path(
    long hand
)
```


### function finalize

```java
protected void finalize()
```


## Protected Attributes Documentation

### variable m_hand

```java
long m_hand;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
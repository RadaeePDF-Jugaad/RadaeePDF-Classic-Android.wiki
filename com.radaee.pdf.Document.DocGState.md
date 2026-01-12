---
title: com.radaee.pdf.Document.DocGState

---

# com.radaee.pdf.Document.DocGState





## Public Functions

|                | Name           |
| -------------- | -------------- |
| boolean | **[SetFillAlpha](com.radaee.pdf.Document.DocGState#function-setfillalpha)**(int alpha)<br>set alpha value for fill and other non-stroke operation  |
| boolean | **[SetStrokeAlpha](com.radaee.pdf.Document.DocGState#function-setstrokealpha)**(int alpha)<br>set alpha value for stroke operation  |
| boolean | **[SetStrokeDash](com.radaee.pdf.Document.DocGState#function-setstrokedash)**(float[] dash, float phase)<br>set dash for stroke operation.  |
| boolean | **[SetBlendMode](com.radaee.pdf.Document.DocGState#function-setblendmode)**(int bmode)<br>set blend mode to graphic state.  |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.Document.DocGState#variable-hand)**  |

## Public Functions Documentation

### function SetFillAlpha

```java
public boolean SetFillAlpha(
    int alpha
)
```

set alpha value for fill and other non-stroke operation 

**Parameters**: 

  * **alpha** range: [0, 255] 


**Return**: true or false 

### function SetStrokeAlpha

```java
public boolean SetStrokeAlpha(
    int alpha
)
```

set alpha value for stroke operation 

**Parameters**: 

  * **alpha** range: [0, 255] 


**Return**: true or false 

### function SetStrokeDash

```java
public boolean SetStrokeDash(
    float[] dash,
    float phase
)
```

set dash for stroke operation. 

**Parameters**: 

  * **dash** dash arra, if null, means set to solid. 
  * **phase** phase value, mostly, it is 0. 


**Return**: true or false. eaxmple:

 [2, 1], 0 means 2 on, 1 off, 2 on, 1 off, …

 [2, 1], 0.5 means 1.5 on, 1 off, 2 on 1 off, …

 for more details, plz see PDF-Reference 1.7 (4.3.2) Line Dash Pattern.

### function SetBlendMode

```java
public boolean SetBlendMode(
    int bmode
)
```

set blend mode to graphic state. 

**Parameters**: 

  * **bmode** 2:Multipy

 3:Screen

 4:Overlay

 5:Darken

 6:Lighten

 7:ColorDodge

 8:ColorBurn

 9:Difference

 10:Exclusion

 11:Hue

 12:Saturation

 13:Color

 14:Luminosity

 others:Normal 


**Return**: true or false. 

## Protected Attributes Documentation

### variable hand

```java
long hand;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
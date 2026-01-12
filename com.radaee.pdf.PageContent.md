---
title: com.radaee.pdf.PageContent

---

# com.radaee.pdf.PageContent





## Public Functions

|                | Name           |
| -------------- | -------------- |
| final void | **[Create](com.radaee.pdf.PageContent#function-create)**()<br>create it.  |
| final void | **[Destroy](com.radaee.pdf.PageContent#function-destroy)**()<br>destroy and free memory.  |
| final void | **[GSSave](com.radaee.pdf.PageContent#function-gssave)**()<br>PDF operator: gs_save, save current GraphicState.  |
| final void | **[GSRestore](com.radaee.pdf.PageContent#function-gsrestore)**()<br>PDF operator: gs_restore, restore GraphicState.  |
| final void | **[GSSetMatrix](com.radaee.pdf.PageContent#function-gssetmatrix)**([Matrix](com.radaee.pdf.Matrix) mat)<br>PDF operator: set matrix.  |
| final void | **[GSSet](com.radaee.pdf.PageContent#function-gsset)**([ResGState](com.radaee.pdf.ResGState) gs)<br>PDF operator: set ExtGraphicState.  |
| final void | **[DrawImage](com.radaee.pdf.PageContent#function-drawimage)**([ResImage](com.radaee.pdf.ResImage) image)<br>PDF operator: show image.  |
| final void | **[DrawForm](com.radaee.pdf.PageContent#function-drawform)**([ResForm](com.radaee.pdf.ResForm) frm)<br>PDF operator: show form.  |
| final void | **[FillPath](com.radaee.pdf.PageContent#function-fillpath)**([Path](com.radaee.pdf.Path) path, boolean winding)<br>fill path.  |
| final void | **[ClipPath](com.radaee.pdf.PageContent#function-clippath)**([Path](com.radaee.pdf.Path) path, boolean winding)<br>set the path as clip path.  |
| final void | **[StrokePath](com.radaee.pdf.PageContent#function-strokepath)**([Path](com.radaee.pdf.Path) path)<br>stroke path.  |
| final void | **[SetFillColor](com.radaee.pdf.PageContent#function-setfillcolor)**(int color)<br>PDF operator: set fill and other operations color.  |
| final void | **[SetStrokeColor](com.radaee.pdf.PageContent#function-setstrokecolor)**(int color)<br>PDF operator: set stroke color.  |
| final void | **[SetStrokeCap](com.radaee.pdf.PageContent#function-setstrokecap)**(int cap)<br>PDF operator: set line cap.  |
| final void | **[SetStrokeJoin](com.radaee.pdf.PageContent#function-setstrokejoin)**(int join)<br>PDF operator: set line join.  |
| final void | **[SetStrokeWidth](com.radaee.pdf.PageContent#function-setstrokewidth)**(float w)<br>PDF operator: set line width.  |
| final void | **[SetStrokeMiter](com.radaee.pdf.PageContent#function-setstrokemiter)**(float miter)<br>PDF operator: set miter limit.  |
| final void | **[SetStrokeDash](com.radaee.pdf.PageContent#function-setstrokedash)**(float[] dash, float phase) |
| final void | **[DrawText](com.radaee.pdf.PageContent#function-drawtext)**(String text)<br>show text  |
| final int | **[DrawText](com.radaee.pdf.PageContent#function-drawtext)**(String text, int align, float width)<br>show text with special width  |
| final int[] | **[DrawText](com.radaee.pdf.PageContent#function-drawtext)**(String text, int align, float width, int max_lines)<br>show text with special width and max line count.  |
| final void | **[TextBegin](com.radaee.pdf.PageContent#function-textbegin)**()<br>PDF operator: begin text and set text position to (0,0).  |
| final void | **[TextEnd](com.radaee.pdf.PageContent#function-textend)**()<br>PDF operator: text end.  |
| final void | **[TextSetCharSpace](com.radaee.pdf.PageContent#function-textsetcharspace)**(float space)<br>PDF operator: set char space(extra space between chars).  |
| final void | **[TextSetWordSpace](com.radaee.pdf.PageContent#function-textsetwordspace)**(float space)<br>PDF operator: set word space(extra space between words spit by blank char ' ' ).  |
| final void | **[TextSetLeading](com.radaee.pdf.PageContent#function-textsetleading)**(float leading)<br>PDF operator: set text leading, height between 2 text lines.  |
| final void | **[TextSetRise](com.radaee.pdf.PageContent#function-textsetrise)**(float rise)<br>PDF operator: set text rise.  |
| final void | **[TextSetHScale](com.radaee.pdf.PageContent#function-textsethscale)**(int scale)<br>PDF operator: set horizon scale for chars.  |
| final void | **[TextNextLine](com.radaee.pdf.PageContent#function-textnextline)**()<br>PDF operator: new a text line.  |
| final void | **[TextMove](com.radaee.pdf.PageContent#function-textmove)**(float x, float y)<br>PDF operator: move text position relative to previous line.  |
| final void | **[TextSetRenderMode](com.radaee.pdf.PageContent#function-textsetrendermode)**(int mode)<br>PDF operator: set text render mode.  |
| final void | **[TextSetFont](com.radaee.pdf.PageContent#function-textsetfont)**([ResFont](com.radaee.pdf.ResFont) font, float size)<br>set text font  |
| final float[] | **[TextGetSize](com.radaee.pdf.PageContent#function-textgetsize)**([ResFont](com.radaee.pdf.ResFont) font, String text, float width, float height, float char_space, float word_space)<br>reserved.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[finalize](com.radaee.pdf.PageContent#function-finalize)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[hand](com.radaee.pdf.PageContent#variable-hand)**  |

## Public Functions Documentation

### function Create

```java
public final void Create()
```

create it. 

### function Destroy

```java
public final void Destroy()
```

destroy and free memory. 

### function GSSave

```java
public final void GSSave()
```

PDF operator: gs_save, save current GraphicState. 

### function GSRestore

```java
public final void GSRestore()
```

PDF operator: gs_restore, restore GraphicState. 

### function GSSetMatrix

```java
public final void GSSetMatrix(
    Matrix mat
)
```

PDF operator: set matrix. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) object 


### function GSSet

```java
public final void GSSet(
    ResGState gs
)
```

PDF operator: set ExtGraphicState. 

**Parameters**: 

  * **gs** [ResGState](com.radaee.pdf.ResGState) object created by [Page.AddResGState()](com.radaee.pdf.Page#function-addresgstate) or Form.AddResGState() 


### function DrawImage

```java
public final void DrawImage(
    ResImage image
)
```

PDF operator: show image. 

**Parameters**: 

  * **image** image object created by [Page.AddResImage()](com.radaee.pdf.Page#function-addresimage) or Form.AddResImage() 


### function DrawForm

```java
public final void DrawForm(
    ResForm frm
)
```

PDF operator: show form. 

**Parameters**: 

  * **frm** Form object created by [Page.AddResForm()](com.radaee.pdf.Page#function-addresform) or Form.AddResForm() 


### function FillPath

```java
public final void FillPath(
    Path path,
    boolean winding
)
```

fill path. 

**Parameters**: 

  * **path** [Path](com.radaee.pdf.Path) object 
  * **winding** winding fill rule? 


### function ClipPath

```java
public final void ClipPath(
    Path path,
    boolean winding
)
```

set the path as clip path. 

**Parameters**: 

  * **path** [Path](com.radaee.pdf.Path) object 
  * **winding** winding fill rule? 


### function StrokePath

```java
public final void StrokePath(
    Path path
)
```

stroke path. 

**Parameters**: 

  * **path** [Path](com.radaee.pdf.Path) object 


### function SetFillColor

```java
public final void SetFillColor(
    int color
)
```

PDF operator: set fill and other operations color. 

**Parameters**: 

  * **color** formatted as 0xRRGGBB, no alpha channel. alpha value shall set by ExtGraphicState(ResGState). 


### function SetStrokeColor

```java
public final void SetStrokeColor(
    int color
)
```

PDF operator: set stroke color. 

**Parameters**: 

  * **color** formatted as 0xRRGGBB, no alpha channel. alpha value shall set by ExtGraphicState(ResGState). 


### function SetStrokeCap

```java
public final void SetStrokeCap(
    int cap
)
```

PDF operator: set line cap. 

**Parameters**: 

  * **cap** 0:butt, 1:round: 2:square 


### function SetStrokeJoin

```java
public final void SetStrokeJoin(
    int join
)
```

PDF operator: set line join. 

**Parameters**: 

  * **join** 0:miter, 1:round, 2:bevel 


### function SetStrokeWidth

```java
public final void SetStrokeWidth(
    float w
)
```

PDF operator: set line width. 

**Parameters**: 

  * **w** line width in PDF coordinate 


### function SetStrokeMiter

```java
public final void SetStrokeMiter(
    float miter
)
```

PDF operator: set miter limit. 

**Parameters**: 

  * **miter** miter limit. 


### function SetStrokeDash

```java
public final void SetStrokeDash(
    float[] dash,
    float phase
)
```


### function DrawText

```java
public final void DrawText(
    String text
)
```

show text 

**Parameters**: 

  * **text** text to show, '\r' or '

' in string start a new line. 


### function DrawText

```java
public final int DrawText(
    String text,
    int align,
    float width
)
```

show text with special width 

**Parameters**: 

  * **text** text to show. 
  * **align** 0:left, 1: middle, 2:right 
  * **width** bounding width to draw text 


**Return**: line count of this text drawing. 

### function DrawText

```java
public final int[] DrawText(
    String text,
    int align,
    float width,
    int max_lines
)
```

show text with special width and max line count. 

**Parameters**: 

  * **text** text to show. 
  * **align** 0:left, 1: middle, 2:right 
  * **width** bounding width to draw text 
  * **max_lines** max line count of this drawing 


**Return**: 2 element as [count of unicodes have drawn, line count have drawn]. 

### function TextBegin

```java
public final void TextBegin()
```

PDF operator: begin text and set text position to (0,0). 

### function TextEnd

```java
public final void TextEnd()
```

PDF operator: text end. 

### function TextSetCharSpace

```java
public final void TextSetCharSpace(
    float space
)
```

PDF operator: set char space(extra space between chars). 

**Parameters**: 

  * **space** char space 


### function TextSetWordSpace

```java
public final void TextSetWordSpace(
    float space
)
```

PDF operator: set word space(extra space between words spit by blank char ' ' ). 

**Parameters**: 

  * **space** word space. 


### function TextSetLeading

```java
public final void TextSetLeading(
    float leading
)
```

PDF operator: set text leading, height between 2 text lines. 

**Parameters**: 

  * **leading** leading in PDF coordinate 


### function TextSetRise

```java
public final void TextSetRise(
    float rise
)
```

PDF operator: set text rise. 

**Parameters**: 

  * **rise** 


### function TextSetHScale

```java
public final void TextSetHScale(
    int scale
)
```

PDF operator: set horizon scale for chars. 

**Parameters**: 

  * **scale** 100 means scale value 1.0f 


### function TextNextLine

```java
public final void TextNextLine()
```

PDF operator: new a text line. 

### function TextMove

```java
public final void TextMove(
    float x,
    float y
)
```

PDF operator: move text position relative to previous line. 

**Parameters**: 

  * **x** in PDF coordinate add to previous line position 
  * **y** in PDF coordinate add to previous line position 


### function TextSetRenderMode

```java
public final void TextSetRenderMode(
    int mode
)
```

PDF operator: set text render mode. 

**Parameters**: 

  * **mode** 

 0: filling

 1: stroke

 2: fill and stroke

 3: do nothing

 4: fill and set clip path

 5: stroke and set clip path

 6: fill/stroke/clip

 7: set clip path. 


### function TextSetFont

```java
public final void TextSetFont(
    ResFont font,
    float size
)
```

set text font 

**Parameters**: 

  * **font** [ResFont](com.radaee.pdf.ResFont) object created by [Page.AddResFont()](com.radaee.pdf.Page#function-addresfont) or Form.AddResFont() 
  * **size** text size in PDF coordinate. 


### function TextGetSize

```java
public final float[] TextGetSize(
    ResFont font,
    String text,
    float width,
    float height,
    float char_space,
    float word_space
)
```

reserved. 

**Parameters**: 

  * **font** 
  * **text** test to display, may container '\r' or '

' 
  * **width** font width 
  * **height** font height 
  * **char_space** 
  * **word_space** 


**Return**: 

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
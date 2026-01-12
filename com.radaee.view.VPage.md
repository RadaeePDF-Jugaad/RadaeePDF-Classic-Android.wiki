---
title: com.radaee.view.VPage

---

# com.radaee.view.VPage





Inherits from [com.radaee.view.ILayoutView.IVPage](com.radaee.view.ILayoutView.IVPage)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| final int | **[GetPageNo](com.radaee.view.VPage#function-getpageno)**() |
| final int | **[GetVX](com.radaee.view.VPage#function-getvx)**(float pdfx) |
| final int | **[GetVY](com.radaee.view.VPage#function-getvy)**(float pdfy) |
| float | **[vGetScale](com.radaee.view.VPage#function-vgetscale)**() |
| final float | **[ToPDFX](com.radaee.view.VPage#function-topdfx)**(float x, float scrollx)<br>map x position in view to PDF coordinate  |
| final float | **[ToPDFY](com.radaee.view.VPage#function-topdfy)**(float y, float scrolly)<br>map y position in view to PDF coordinate  |
| final float | **[ToDIBX](com.radaee.view.VPage#function-todibx)**(float x)<br>map x to [DIB](com.radaee.pdf.DIB) coordinate  |
| final float | **[ToDIBY](com.radaee.view.VPage#function-todiby)**(float y)<br>map y to [DIB](com.radaee.pdf.DIB) coordinate  |
| final float | **[ToPDFSize](com.radaee.view.VPage#function-topdfsize)**(float val) |
| final [Matrix](com.radaee.pdf.Matrix) | **[CreateInvertMatrix](com.radaee.view.VPage#function-createinvertmatrix)**(float scrollx, float scrolly)<br>create an Inverted [Matrix](com.radaee.pdf.Matrix) maps screen coordinate to PDF coordinate.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[VPage](com.radaee.view.VPage#function-vpage)**([Document](com.radaee.pdf.Document) doc, int pageno, int cw, int ch, Bitmap.Config bmp_format) |
| final int | **[GetX](com.radaee.view.VPage#function-getx)**() |
| final void | **[SetX](com.radaee.view.VPage#function-setx)**(int x) |
| final int | **[GetY](com.radaee.view.VPage#function-gety)**() |
| final int | **[GetWidth](com.radaee.view.VPage#function-getwidth)**() |
| final int | **[GetHeight](com.radaee.view.VPage#function-getheight)**() |
| final float | **[GetPDFX](com.radaee.view.VPage#function-getpdfx)**(int vx) |
| final float | **[GetPDFY](com.radaee.view.VPage#function-getpdfy)**(int vy) |
| int | **[LocVert](com.radaee.view.VPage#function-locvert)**(int y, int gap_half) |
| int | **[LocHorz](com.radaee.view.VPage#function-lochorz)**(int x, int gap_half) |
| void | **[vDestroy](com.radaee.view.VPage#function-vdestroy)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback) |
| void | **[vLayout](com.radaee.view.VPage#function-vlayout)**(int x, int y, float scale, boolean clip) |
| void | **[vClips](com.radaee.view.VPage#function-vclips)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, boolean clip) |
| void | **[vEndPage](com.radaee.view.VPage#function-vendpage)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback) |
| boolean | **[vFinished](com.radaee.view.VPage#function-vfinished)**() |
| void | **[vRenderAsync](com.radaee.view.VPage#function-vrenderasync)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, int vx, int vy, int vw, int vh) |
| void | **[vRenderSync](com.radaee.view.VPage#function-vrendersync)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, int vx, int vy, int vw, int vh) |
| void | **[vCacheStart](com.radaee.view.VPage#function-vcachestart)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, float pdfx1, float pdfy1, float pdfx2, float pdfy2) |
| void | **[vCacheStart0](com.radaee.view.VPage#function-vcachestart0)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, float pdfx, float pdfy) |
| void | **[vCacheStart1](com.radaee.view.VPage#function-vcachestart1)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback) |
| void | **[vCacheStart2](com.radaee.view.VPage#function-vcachestart2)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, float pdfx, float pdfy) |
| void | **[vCacheEnd](com.radaee.view.VPage#function-vcacheend)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback) |
| void | **[vDraw](com.radaee.view.VPage#function-vdraw)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, [BMP](com.radaee.pdf.BMP) bmp, int vx, int vy) |
| boolean | **[vDrawStep1](com.radaee.view.VPage#function-vdrawstep1)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, Canvas canvas) |
| void | **[vDrawStep2](com.radaee.view.VPage#function-vdrawstep2)**([BMP](com.radaee.pdf.BMP) bmp) |
| void | **[vDrawEnd](com.radaee.view.VPage#function-vdrawend)**() |
| void | **[vDraw](com.radaee.view.VPage#function-vdraw)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, Canvas canvas, int vx, int vy) |
| void | **[vZoomStart](com.radaee.view.VPage#function-vzoomstart)**(Bitmap.Config bmp_format) |
| void | **[vZoomConfirmed](com.radaee.view.VPage#function-vzoomconfirmed)**([VNPage.VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, int vx, int vy, int vw, int vh) |
| void | **[vZoomEnd](com.radaee.view.VPage#function-vzoomend)**() |

## Public Functions Documentation

### function GetPageNo

```java
public final int GetPageNo()
```


**Reimplements**: [com.radaee.view.ILayoutView.IVPage.GetPageNo](com.radaee.view.ILayoutView.IVPage#function-getpageno)


### function GetVX

```java
public final int GetVX(
    float pdfx
)
```


**Reimplements**: [com.radaee.view.ILayoutView.IVPage.GetVX](com.radaee.view.ILayoutView.IVPage#function-getvx)


### function GetVY

```java
public final int GetVY(
    float pdfy
)
```


**Reimplements**: [com.radaee.view.ILayoutView.IVPage.GetVY](com.radaee.view.ILayoutView.IVPage#function-getvy)


### function vGetScale

```java
public float vGetScale()
```


### function ToPDFX

```java
public final float ToPDFX(
    float x,
    float scrollx
)
```

map x position in view to PDF coordinate 

**Parameters**: 

  * **x** x position in view 
  * **scrollx** x scroll position 


**Return**: 

**Reimplements**: [com.radaee.view.ILayoutView.IVPage.ToPDFX](com.radaee.view.ILayoutView.IVPage#function-topdfx)


### function ToPDFY

```java
public final float ToPDFY(
    float y,
    float scrolly
)
```

map y position in view to PDF coordinate 

**Parameters**: 

  * **y** y position in view 
  * **scrolly** y scroll position 


**Return**: 

**Reimplements**: [com.radaee.view.ILayoutView.IVPage.ToPDFY](com.radaee.view.ILayoutView.IVPage#function-topdfy)


### function ToDIBX

```java
public final float ToDIBX(
    float x
)
```

map x to [DIB](com.radaee.pdf.DIB) coordinate 

**Parameters**: 

  * **x** x position in PDF coordinate 


**Return**: 

**Reimplements**: [com.radaee.view.ILayoutView.IVPage.ToDIBX](com.radaee.view.ILayoutView.IVPage#function-todibx)


### function ToDIBY

```java
public final float ToDIBY(
    float y
)
```

map y to [DIB](com.radaee.pdf.DIB) coordinate 

**Parameters**: 

  * **y** y position in PDF coordinate 


**Return**: 

**Reimplements**: [com.radaee.view.ILayoutView.IVPage.ToDIBY](com.radaee.view.ILayoutView.IVPage#function-todiby)


### function ToPDFSize

```java
public final float ToPDFSize(
    float val
)
```


**Reimplements**: [com.radaee.view.ILayoutView.IVPage.ToPDFSize](com.radaee.view.ILayoutView.IVPage#function-topdfsize)


### function CreateInvertMatrix

```java
public final Matrix CreateInvertMatrix(
    float scrollx,
    float scrolly
)
```

create an Inverted [Matrix](com.radaee.pdf.Matrix) maps screen coordinate to PDF coordinate. 

**Parameters**: 

  * **scrollx** current x for [PDFView](com.radaee.view.PDFView)
  * **scrolly** current y for [PDFView](com.radaee.view.PDFView)


**Return**: 

**Reimplements**: [com.radaee.view.ILayoutView.IVPage.CreateInvertMatrix](com.radaee.view.ILayoutView.IVPage#function-createinvertmatrix)


## Protected Functions Documentation

### function VPage

```java
protected VPage(
    Document doc,
    int pageno,
    int cw,
    int ch,
    Bitmap.Config bmp_format
)
```


### function GetX

```java
protected final int GetX()
```


### function SetX

```java
protected final void SetX(
    int x
)
```


### function GetY

```java
protected final int GetY()
```


### function GetWidth

```java
protected final int GetWidth()
```


### function GetHeight

```java
protected final int GetHeight()
```


### function GetPDFX

```java
protected final float GetPDFX(
    int vx
)
```


### function GetPDFY

```java
protected final float GetPDFY(
    int vy
)
```


### function LocVert

```java
protected int LocVert(
    int y,
    int gap_half
)
```


### function LocHorz

```java
protected int LocHorz(
    int x,
    int gap_half
)
```


### function vDestroy

```java
protected void vDestroy(
    VNPage.VNPageListener callback
)
```


### function vLayout

```java
protected void vLayout(
    int x,
    int y,
    float scale,
    boolean clip
)
```


### function vClips

```java
protected void vClips(
    VNPage.VNPageListener callback,
    boolean clip
)
```


### function vEndPage

```java
protected void vEndPage(
    VNPage.VNPageListener callback
)
```


### function vFinished

```java
protected boolean vFinished()
```


### function vRenderAsync

```java
protected void vRenderAsync(
    VNPage.VNPageListener callback,
    int vx,
    int vy,
    int vw,
    int vh
)
```


### function vRenderSync

```java
protected void vRenderSync(
    VNPage.VNPageListener callback,
    int vx,
    int vy,
    int vw,
    int vh
)
```


### function vCacheStart

```java
protected void vCacheStart(
    VNPage.VNPageListener callback,
    float pdfx1,
    float pdfy1,
    float pdfx2,
    float pdfy2
)
```


### function vCacheStart0

```java
protected void vCacheStart0(
    VNPage.VNPageListener callback,
    float pdfx,
    float pdfy
)
```


### function vCacheStart1

```java
protected void vCacheStart1(
    VNPage.VNPageListener callback
)
```


### function vCacheStart2

```java
protected void vCacheStart2(
    VNPage.VNPageListener callback,
    float pdfx,
    float pdfy
)
```


### function vCacheEnd

```java
protected void vCacheEnd(
    VNPage.VNPageListener callback
)
```


### function vDraw

```java
protected void vDraw(
    VNPage.VNPageListener callback,
    BMP bmp,
    int vx,
    int vy
)
```


### function vDrawStep1

```java
protected boolean vDrawStep1(
    VNPage.VNPageListener callback,
    Canvas canvas
)
```


### function vDrawStep2

```java
protected void vDrawStep2(
    BMP bmp
)
```


### function vDrawEnd

```java
protected void vDrawEnd()
```


### function vDraw

```java
protected void vDraw(
    VNPage.VNPageListener callback,
    Canvas canvas,
    int vx,
    int vy
)
```


### function vZoomStart

```java
protected void vZoomStart(
    Bitmap.Config bmp_format
)
```


### function vZoomConfirmed

```java
protected void vZoomConfirmed(
    VNPage.VNPageListener callback,
    int vx,
    int vy,
    int vw,
    int vh
)
```


### function vZoomEnd

```java
protected void vZoomEnd()
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
---
title: com.radaee.pdf.VNPage

---

# com.radaee.pdf.VNPage





## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[VNPageListener](com.radaee.pdf.VNPage.VNPageListener)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| native void | **[destroy](com.radaee.pdf.VNPage#function-destroy)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback) |
| native boolean | **[blkRendered](com.radaee.pdf.VNPage#function-blkrendered)**(long vpage) |
| native boolean | **[blkDraw](com.radaee.pdf.VNPage#function-blkdraw)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, Canvas canvas, float pdfx1, float pdfy1, float pdfx2, float pdfy2, int x, int y) |
| native void | **[blkStart](com.radaee.pdf.VNPage#function-blkstart)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, float pdfx1, float pdfy1, float pdfx2, float pdfy2) |
| native void | **[blkStart0](com.radaee.pdf.VNPage#function-blkstart0)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, float pdfx, float pdfy) |
| native void | **[blkStart1](com.radaee.pdf.VNPage#function-blkstart1)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback) |
| native void | **[blkStart2](com.radaee.pdf.VNPage#function-blkstart2)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, float pdfx, float pdfy) |
| native void | **[blkEnd](com.radaee.pdf.VNPage#function-blkend)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback) |
| native int | **[getPageNo](com.radaee.pdf.VNPage#function-getpageno)**(long vpage) |
| native int | **[getX](com.radaee.pdf.VNPage#function-getx)**(long vpage) |
| native void | **[setX](com.radaee.pdf.VNPage#function-setx)**(long vpage, int x) |
| native int | **[getY](com.radaee.pdf.VNPage#function-gety)**(long vpage) |
| native int | **[getWidth](com.radaee.pdf.VNPage#function-getwidth)**(long vpage) |
| native int | **[getHeight](com.radaee.pdf.VNPage#function-getheight)**(long vpage) |
| native int | **[getVX](com.radaee.pdf.VNPage#function-getvx)**(long vpage, float pdfx) |
| native int | **[getVY](com.radaee.pdf.VNPage#function-getvy)**(long vpage, float pdfy) |
| native float | **[getPDFX](com.radaee.pdf.VNPage#function-getpdfx)**(long vpage, int vx) |
| native float | **[getPDFY](com.radaee.pdf.VNPage#function-getpdfy)**(long vpage, int vy) |
| native float | **[toPDFX](com.radaee.pdf.VNPage#function-topdfx)**(long vpage, float x, float scrollx) |
| native float | **[toPDFY](com.radaee.pdf.VNPage#function-topdfy)**(long vpage, float y, float scrolly) |
| native float | **[toDIBX](com.radaee.pdf.VNPage#function-todibx)**(long vpage, float x) |
| native float | **[toDIBY](com.radaee.pdf.VNPage#function-todiby)**(long vpage, float y) |
| native float | **[toPDFSize](com.radaee.pdf.VNPage#function-topdfsize)**(long vpage, float val) |
| native int | **[locVert](com.radaee.pdf.VNPage#function-locvert)**(long vpage, int y, int gap_half) |
| native int | **[lovHorz](com.radaee.pdf.VNPage#function-lovhorz)**(long vpage, int x, int gap_half) |
| native void | **[layout](com.radaee.pdf.VNPage#function-layout)**(long vpage, int x, int y, float scale, boolean clip) |
| native void | **[clips](com.radaee.pdf.VNPage#function-clips)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, boolean clip) |
| native void | **[endPage](com.radaee.pdf.VNPage#function-endpage)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback) |
| native boolean | **[finished](com.radaee.pdf.VNPage#function-finished)**(long vpage) |
| native void | **[renderAsync](com.radaee.pdf.VNPage#function-renderasync)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, int vx, int vy, int vw, int vh) |
| native void | **[renderSync](com.radaee.pdf.VNPage#function-rendersync)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, int vx, int vy, int vw, int vh) |
| long | **[Draw](com.radaee.pdf.VNPage#function-draw)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, [BMP](com.radaee.pdf.BMP) bmp, int vx, int vy) |
| native boolean | **[drawStep1](com.radaee.pdf.VNPage#function-drawstep1)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, Canvas canvas, long result) |
| void | **[DrawStep2](com.radaee.pdf.VNPage#function-drawstep2)**(long vpage, [BMP](com.radaee.pdf.BMP) bmp, long result) |
| native void | **[resultDestroy](com.radaee.pdf.VNPage#function-resultdestroy)**(long result) |
| void | **[ZoomStart](com.radaee.pdf.VNPage#function-zoomstart)**(long vpage, [BMP](com.radaee.pdf.BMP) bmp, int bits) |
| native void | **[zoomConfirm](com.radaee.pdf.VNPage#function-zoomconfirm)**(long vpage, [VNPageListener](com.radaee.pdf.VNPage.VNPageListener) callback, int vx, int vy, int vw, int vh) |
| [Matrix](com.radaee.pdf.Matrix) | **[InvertMatrix](com.radaee.pdf.VNPage#function-invertmatrix)**(long vpage, float scrollx, float scrolly) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| native long | **[create](com.radaee.pdf.VNPage#function-create)**(long doc, int pageno, int cw, int ch, Bitmap.Config format) |
| native long | **[createFromSuperDoc](com.radaee.pdf.VNPage#function-createfromsuperdoc)**(long super_doc, int pageno, int cw, int ch, Bitmap.Config format) |

## Public Functions Documentation

### function destroy

```java
public static native void destroy(
    long vpage,
    VNPageListener callback
)
```


### function blkRendered

```java
public static native boolean blkRendered(
    long vpage
)
```


### function blkDraw

```java
public static native boolean blkDraw(
    long vpage,
    VNPageListener callback,
    Canvas canvas,
    float pdfx1,
    float pdfy1,
    float pdfx2,
    float pdfy2,
    int x,
    int y
)
```


### function blkStart

```java
public static native void blkStart(
    long vpage,
    VNPageListener callback,
    float pdfx1,
    float pdfy1,
    float pdfx2,
    float pdfy2
)
```


### function blkStart0

```java
public static native void blkStart0(
    long vpage,
    VNPageListener callback,
    float pdfx,
    float pdfy
)
```


### function blkStart1

```java
public static native void blkStart1(
    long vpage,
    VNPageListener callback
)
```


### function blkStart2

```java
public static native void blkStart2(
    long vpage,
    VNPageListener callback,
    float pdfx,
    float pdfy
)
```


### function blkEnd

```java
public static native void blkEnd(
    long vpage,
    VNPageListener callback
)
```


### function getPageNo

```java
public static native int getPageNo(
    long vpage
)
```


### function getX

```java
public static native int getX(
    long vpage
)
```


### function setX

```java
public static native void setX(
    long vpage,
    int x
)
```


### function getY

```java
public static native int getY(
    long vpage
)
```


### function getWidth

```java
public static native int getWidth(
    long vpage
)
```


### function getHeight

```java
public static native int getHeight(
    long vpage
)
```


### function getVX

```java
public static native int getVX(
    long vpage,
    float pdfx
)
```


### function getVY

```java
public static native int getVY(
    long vpage,
    float pdfy
)
```


### function getPDFX

```java
public static native float getPDFX(
    long vpage,
    int vx
)
```


### function getPDFY

```java
public static native float getPDFY(
    long vpage,
    int vy
)
```


### function toPDFX

```java
public static native float toPDFX(
    long vpage,
    float x,
    float scrollx
)
```


### function toPDFY

```java
public static native float toPDFY(
    long vpage,
    float y,
    float scrolly
)
```


### function toDIBX

```java
public static native float toDIBX(
    long vpage,
    float x
)
```


### function toDIBY

```java
public static native float toDIBY(
    long vpage,
    float y
)
```


### function toPDFSize

```java
public static native float toPDFSize(
    long vpage,
    float val
)
```


### function locVert

```java
public static native int locVert(
    long vpage,
    int y,
    int gap_half
)
```


### function lovHorz

```java
public static native int lovHorz(
    long vpage,
    int x,
    int gap_half
)
```


### function layout

```java
public static native void layout(
    long vpage,
    int x,
    int y,
    float scale,
    boolean clip
)
```


### function clips

```java
public static native void clips(
    long vpage,
    VNPageListener callback,
    boolean clip
)
```


### function endPage

```java
public static native void endPage(
    long vpage,
    VNPageListener callback
)
```


### function finished

```java
public static native boolean finished(
    long vpage
)
```


### function renderAsync

```java
public static native void renderAsync(
    long vpage,
    VNPageListener callback,
    int vx,
    int vy,
    int vw,
    int vh
)
```


### function renderSync

```java
public static native void renderSync(
    long vpage,
    VNPageListener callback,
    int vx,
    int vy,
    int vw,
    int vh
)
```


### function Draw

```java
public static long Draw(
    long vpage,
    VNPageListener callback,
    BMP bmp,
    int vx,
    int vy
)
```


### function drawStep1

```java
public static native boolean drawStep1(
    long vpage,
    VNPageListener callback,
    Canvas canvas,
    long result
)
```


### function DrawStep2

```java
public static void DrawStep2(
    long vpage,
    BMP bmp,
    long result
)
```


### function resultDestroy

```java
public static native void resultDestroy(
    long result
)
```


### function ZoomStart

```java
public static void ZoomStart(
    long vpage,
    BMP bmp,
    int bits
)
```


### function zoomConfirm

```java
public static native void zoomConfirm(
    long vpage,
    VNPageListener callback,
    int vx,
    int vy,
    int vw,
    int vh
)
```


### function InvertMatrix

```java
public static Matrix InvertMatrix(
    long vpage,
    float scrollx,
    float scrolly
)
```


## Protected Functions Documentation

### function create

```java
protected static native long create(
    long doc,
    int pageno,
    int cw,
    int ch,
    Bitmap.Config format
)
```


### function createFromSuperDoc

```java
protected static native long createFromSuperDoc(
    long super_doc,
    int pageno,
    int cw,
    int ch,
    Bitmap.Config format
)
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
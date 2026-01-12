---
title: com.radaee.view.ILayoutView.IVPage

---

# com.radaee.view.ILayoutView.IVPage





Inherited by [com.radaee.view.GLPage](com.radaee.view.GLPage), [com.radaee.view.VPage](com.radaee.view.VPage)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| int | **[GetPageNo](com.radaee.view.ILayoutView.IVPage#function-getpageno)**() |
| int | **[GetVX](com.radaee.view.ILayoutView.IVPage#function-getvx)**(float pdfx) |
| int | **[GetVY](com.radaee.view.ILayoutView.IVPage#function-getvy)**(float pdfy) |
| float | **[ToPDFX](com.radaee.view.ILayoutView.IVPage#function-topdfx)**(float x, float scrollx) |
| float | **[ToPDFY](com.radaee.view.ILayoutView.IVPage#function-topdfy)**(float y, float scrolly) |
| float | **[ToDIBX](com.radaee.view.ILayoutView.IVPage#function-todibx)**(float x) |
| float | **[ToDIBY](com.radaee.view.ILayoutView.IVPage#function-todiby)**(float y) |
| float | **[ToPDFSize](com.radaee.view.ILayoutView.IVPage#function-topdfsize)**(float val) |
| [Matrix](com.radaee.pdf.Matrix) | **[CreateInvertMatrix](com.radaee.view.ILayoutView.IVPage#function-createinvertmatrix)**(float scrollx, float scrolly) |

## Public Functions Documentation

### function GetPageNo

```java
public int GetPageNo()
```


**Reimplemented by**: [com.radaee.view.GLPage.GetPageNo](com.radaee.view.GLPage#function-getpageno), [com.radaee.view.VPage.GetPageNo](com.radaee.view.VPage#function-getpageno)


### function GetVX

```java
public int GetVX(
    float pdfx
)
```


**Reimplemented by**: [com.radaee.view.GLPage.GetVX](com.radaee.view.GLPage#function-getvx), [com.radaee.view.VPage.GetVX](com.radaee.view.VPage#function-getvx)


### function GetVY

```java
public int GetVY(
    float pdfy
)
```


**Reimplemented by**: [com.radaee.view.GLPage.GetVY](com.radaee.view.GLPage#function-getvy), [com.radaee.view.VPage.GetVY](com.radaee.view.VPage#function-getvy)


### function ToPDFX

```java
public float ToPDFX(
    float x,
    float scrollx
)
```


**Reimplemented by**: [com.radaee.view.GLPage.ToPDFX](com.radaee.view.GLPage#function-topdfx), [com.radaee.view.VPage.ToPDFX](com.radaee.view.VPage#function-topdfx)


### function ToPDFY

```java
public float ToPDFY(
    float y,
    float scrolly
)
```


**Reimplemented by**: [com.radaee.view.GLPage.ToPDFY](com.radaee.view.GLPage#function-topdfy), [com.radaee.view.VPage.ToPDFY](com.radaee.view.VPage#function-topdfy)


### function ToDIBX

```java
public float ToDIBX(
    float x
)
```


**Reimplemented by**: [com.radaee.view.GLPage.ToDIBX](com.radaee.view.GLPage#function-todibx), [com.radaee.view.VPage.ToDIBX](com.radaee.view.VPage#function-todibx)


### function ToDIBY

```java
public float ToDIBY(
    float y
)
```


**Reimplemented by**: [com.radaee.view.GLPage.ToDIBY](com.radaee.view.GLPage#function-todiby), [com.radaee.view.VPage.ToDIBY](com.radaee.view.VPage#function-todiby)


### function ToPDFSize

```java
public float ToPDFSize(
    float val
)
```


**Reimplemented by**: [com.radaee.view.GLPage.ToPDFSize](com.radaee.view.GLPage#function-topdfsize), [com.radaee.view.VPage.ToPDFSize](com.radaee.view.VPage#function-topdfsize)


### function CreateInvertMatrix

```java
public Matrix CreateInvertMatrix(
    float scrollx,
    float scrolly
)
```


**Reimplemented by**: [com.radaee.view.GLPage.CreateInvertMatrix](com.radaee.view.GLPage#function-createinvertmatrix), [com.radaee.view.VPage.CreateInvertMatrix](com.radaee.view.VPage#function-createinvertmatrix)


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
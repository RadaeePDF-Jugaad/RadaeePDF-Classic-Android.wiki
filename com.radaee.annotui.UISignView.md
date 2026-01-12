---
title: com.radaee.annotui.UISignView

---

# com.radaee.annotui.UISignView





Inherits from View

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[UISignView](com.radaee.annotui.UISignView#function-uisignview)**(Context context) |
| | **[UISignView](com.radaee.annotui.UISignView#function-uisignview)**(Context context, AttributeSet attrs) |
| void | **[SignSetParameter](com.radaee.annotui.UISignView#function-signsetparameter)**(int color, float width) |
| [com.radaee.pdf.Path](com.radaee.pdf.Path) | **[SignGetPath](com.radaee.annotui.UISignView#function-signgetpath)**() |
| Bitmap | **[SignGetBmp](com.radaee.annotui.UISignView#function-signgetbmp)**() |
| void | **[SignReset](com.radaee.annotui.UISignView#function-signreset)**() |
| [Document.DocForm](com.radaee.pdf.Document.DocForm) | **[SignMakeForm](com.radaee.annotui.UISignView#function-signmakeform)**([Document](com.radaee.pdf.Document) doc, [Page.Annotation](com.radaee.pdf.Page.Annotation) annot) |
| boolean | **[onTouchEvent](com.radaee.annotui.UISignView#function-ontouchevent)**(MotionEvent event) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[onDraw](com.radaee.annotui.UISignView#function-ondraw)**(Canvas canvas) |

## Public Functions Documentation

### function UISignView

```java
public UISignView(
    Context context
)
```


### function UISignView

```java
public UISignView(
    Context context,
    AttributeSet attrs
)
```


### function SignSetParameter

```java
public void SignSetParameter(
    int color,
    float width
)
```


### function SignGetPath

```java
public com.radaee.pdf.Path SignGetPath()
```


### function SignGetBmp

```java
public Bitmap SignGetBmp()
```


### function SignReset

```java
public void SignReset()
```


### function SignMakeForm

```java
public Document.DocForm SignMakeForm(
    Document doc,
    Page.Annotation annot
)
```


### function onTouchEvent

```java
public boolean onTouchEvent(
    MotionEvent event
)
```


## Protected Functions Documentation

### function onDraw

```java
protected void onDraw(
    Canvas canvas
)
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
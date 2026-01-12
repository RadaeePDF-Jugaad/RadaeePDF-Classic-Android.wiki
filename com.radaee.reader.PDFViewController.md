---
title: com.radaee.reader.PDFViewController

---

# com.radaee.reader.PDFViewController





Inherits from SeekBar.OnSeekBarChangeListener

## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[PDFViewControllerCallback](com.radaee.reader.PDFViewController.PDFViewControllerCallback)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFViewController](com.radaee.reader.PDFViewController#function-pdfviewcontroller)**(RelativeLayout parent, [ILayoutView](com.radaee.view.ILayoutView) view, [PDFViewControllerCallback](com.radaee.reader.PDFViewController.PDFViewControllerCallback) callback) |
| int | **[getFileState](com.radaee.reader.PDFViewController#function-getfilestate)**() |
| [PDFThumbView](com.radaee.util.PDFThumbView) | **[GetThumbView](com.radaee.reader.PDFViewController#function-getthumbview)**() |
| void | **[SetPagesListener](com.radaee.reader.PDFViewController#function-setpageslistener)**(OnClickListener listener) |
| void | **[setNavigationMode](com.radaee.reader.PDFViewController#function-setnavigationmode)**(int navigationMode)<br>Set the navigation mode between (thumb view or seekbar).  |
| void | **[OnAnnotTapped](com.radaee.reader.PDFViewController#function-onannottapped)**(int pageno, [Annotation](com.radaee.pdf.Page.Annotation) annot) |
| void | **[OnBlankTapped](com.radaee.reader.PDFViewController#function-onblanktapped)**() |
| void | **[OnSelectEnd](com.radaee.reader.PDFViewController#function-onselectend)**(String text) |
| void | **[onProgressChanged](com.radaee.reader.PDFViewController#function-onprogresschanged)**(SeekBar arg0, int arg1, boolean arg2) |
| void | **[onStartTrackingTouch](com.radaee.reader.PDFViewController#function-onstarttrackingtouch)**(SeekBar arg0) |
| void | **[onStopTrackingTouch](com.radaee.reader.PDFViewController#function-onstoptrackingtouch)**(SeekBar arg0) |
| void | **[OnPageChanged](com.radaee.reader.PDFViewController#function-onpagechanged)**(int pageno) |
| void | **[onPageModified](com.radaee.reader.PDFViewController#function-onpagemodified)**(int pageno) |
| boolean | **[OnBackPressed](com.radaee.reader.PDFViewController#function-onbackpressed)**() |
| void | **[onDestroy](com.radaee.reader.PDFViewController#function-ondestroy)**() |
| String | **[getFindQuery](com.radaee.reader.PDFViewController#function-getfindquery)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| final int | **[NOT_MODIFIED](com.radaee.reader.PDFViewController#variable-not-modified)**  |
| final int | **[MODIFIED_NOT_SAVED](com.radaee.reader.PDFViewController#variable-modified-not-saved)**  |
| final int | **[MODIFIED_AND_SAVED](com.radaee.reader.PDFViewController#variable-modified-and-saved)**  |
| final int | **[BAR_NONE](com.radaee.reader.PDFViewController#variable-bar-none)**  |
| final int | **[BAR_CMD](com.radaee.reader.PDFViewController#variable-bar-cmd)**  |
| final int | **[BAR_ANNOT](com.radaee.reader.PDFViewController#variable-bar-annot)**  |
| final int | **[BAR_FIND](com.radaee.reader.PDFViewController#variable-bar-find)**  |
| final int | **[NAVIGATION_THUMBS](com.radaee.reader.PDFViewController#variable-navigation-thumbs)**  |
| final int | **[NAVIGATION_SEEK](com.radaee.reader.PDFViewController#variable-navigation-seek)**  |

## Public Functions Documentation

### function PDFViewController

```java
public PDFViewController(
    RelativeLayout parent,
    ILayoutView view,
    PDFViewControllerCallback callback
)
```


### function getFileState

```java
public int getFileState()
```


### function GetThumbView

```java
public PDFThumbView GetThumbView()
```


### function SetPagesListener

```java
public void SetPagesListener(
    OnClickListener listener
)
```


### function setNavigationMode

```java
public void setNavigationMode(
    int navigationMode
)
```

Set the navigation mode between (thumb view or seekbar). 

**Parameters**: 

  * **navigationModethe** navigation mode must be one of the following values: 0 (NAVIGATION_THUMBS) for Thumb view mode 1 (NAVIGATION_SEEK) for seekbar mode 


### function OnAnnotTapped

```java
public void OnAnnotTapped(
    int pageno,
    Annotation annot
)
```


### function OnBlankTapped

```java
public void OnBlankTapped()
```


### function OnSelectEnd

```java
public void OnSelectEnd(
    String text
)
```


### function onProgressChanged

```java
public void onProgressChanged(
    SeekBar arg0,
    int arg1,
    boolean arg2
)
```


### function onStartTrackingTouch

```java
public void onStartTrackingTouch(
    SeekBar arg0
)
```


### function onStopTrackingTouch

```java
public void onStopTrackingTouch(
    SeekBar arg0
)
```


### function OnPageChanged

```java
public void OnPageChanged(
    int pageno
)
```


### function onPageModified

```java
public void onPageModified(
    int pageno
)
```


### function OnBackPressed

```java
public boolean OnBackPressed()
```


### function onDestroy

```java
public void onDestroy()
```


### function getFindQuery

```java
public String getFindQuery()
```


## Public Attributes Documentation

### variable NOT_MODIFIED

```java
static final int NOT_MODIFIED = 0;
```


### variable MODIFIED_NOT_SAVED

```java
static final int MODIFIED_NOT_SAVED = 1;
```


### variable MODIFIED_AND_SAVED

```java
static final int MODIFIED_AND_SAVED = 2;
```


### variable BAR_NONE

```java
static final int BAR_NONE = 0;
```


### variable BAR_CMD

```java
static final int BAR_CMD = 1;
```


### variable BAR_ANNOT

```java
static final int BAR_ANNOT = 2;
```


### variable BAR_FIND

```java
static final int BAR_FIND = 3;
```


### variable NAVIGATION_THUMBS

```java
static final int NAVIGATION_THUMBS = 0;
```


### variable NAVIGATION_SEEK

```java
static final int NAVIGATION_SEEK = 1;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
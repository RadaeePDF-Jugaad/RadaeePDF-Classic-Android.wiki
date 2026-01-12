---
title: com.radaee.annotui.UIAnnotDlgSign

---

# com.radaee.annotui.UIAnnotDlgSign





Inherits from [com.radaee.annotui.UIAnnotDlg](com.radaee.annotui.UIAnnotDlg), AlertDialog.Builder

## Public Functions

|                | Name           |
| -------------- | -------------- |
| float | **[dp2px](com.radaee.annotui.UIAnnotDlgSign#function-dp2px)**(Context context, float dpValue) |
| | **[UIAnnotDlgSign](com.radaee.annotui.UIAnnotDlgSign#function-uiannotdlgsign)**(final Context ctx) |
| void | **[show](com.radaee.annotui.UIAnnotDlgSign#function-show)**([Page.Annotation](com.radaee.pdf.Page.Annotation) annot, [Document](com.radaee.pdf.Document) doc, [UIAnnotMenu.IMemnuCallback](com.radaee.annotui.UIAnnotMenu.IMemnuCallback) callBack) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[forceWrapContent](com.radaee.annotui.UIAnnotDlgSign#function-forcewrapcontent)**(View v) |

## Additional inherited members

**Public Functions inherited from [com.radaee.annotui.UIAnnotDlg](com.radaee.annotui.UIAnnotDlg)**

|                | Name           |
| -------------- | -------------- |
| | **[UIAnnotDlg](com.radaee.annotui.UIAnnotDlg#function-uiannotdlg)**(RelativeLayout view) |

**Protected Attributes inherited from [com.radaee.annotui.UIAnnotDlg](com.radaee.annotui.UIAnnotDlg)**

|                | Name           |
| -------------- | -------------- |
| [Page.Annotation](com.radaee.pdf.Page.Annotation) | **[m_annot](com.radaee.annotui.UIAnnotDlg#variable-m-annot)**  |
| RelativeLayout | **[m_layout](com.radaee.annotui.UIAnnotDlg#variable-m-layout)**  |
| [UIAnnotMenu.IMemnuCallback](com.radaee.annotui.UIAnnotMenu.IMemnuCallback) | **[m_callback](com.radaee.annotui.UIAnnotDlg#variable-m-callback)**  |


## Public Functions Documentation

### function dp2px

```java
public static float dp2px(
    Context context,
    float dpValue
)
```


### function UIAnnotDlgSign

```java
public UIAnnotDlgSign(
    final Context ctx
)
```


### function show

```java
public void show(
    Page.Annotation annot,
    Document doc,
    UIAnnotMenu.IMemnuCallback callBack
)
```


## Protected Functions Documentation

### function forceWrapContent

```java
protected void forceWrapContent(
    View v
)
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
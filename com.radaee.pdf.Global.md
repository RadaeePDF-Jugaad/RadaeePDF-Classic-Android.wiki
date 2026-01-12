---
title: com.radaee.pdf.Global
summary: class for Global setting. 

---

# com.radaee.pdf.Global



class for [Global]() setting.  [More...](#detailed-description)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| native float | **[sqrtf](com.radaee.pdf.Global#function-sqrtf)**(float v) |
| native boolean | **[setDither16Grays](com.radaee.pdf.Global#function-setdither16grays)**(int[] vals) |
| native boolean | **[dither16Grays](com.radaee.pdf.Global#function-dither16grays)**(Bitmap bitmap) |
| native boolean | **[invertBmp](com.radaee.pdf.Global#function-invertbmp)**(Bitmap bitmap) |
| native void | **[hideAnnots](com.radaee.pdf.Global#function-hideannots)**(boolean hide)<br>hide all annotations when render pages?  |
| native boolean | **[drawAnnotIcon](com.radaee.pdf.Global#function-drawannoticon)**(int annot_type, int icon, Bitmap bitmap)<br>draw icon to Bitmap object  |
| void | **[DrawScroll](com.radaee.pdf.Global#function-drawscroll)**(Bitmap bmp, [DIB](com.radaee.pdf.DIB) dib1, [DIB](com.radaee.pdf.DIB) dib2, int x, int y, int style, int back_side_clr)<br>deprecated, not used for developer any more, referenced form deprecated class.  |
| native void | **[setAnnotTransparency](com.radaee.pdf.Global#function-setannottransparency)**(int color)<br>set annotation transparency color.  |
| boolean | **[Init](com.radaee.pdf.Global#function-init)**(ContextWrapper act)<br>global initialize function.  |
| void | **[default_config](com.radaee.pdf.Global#function-default-config)**()<br>reset to default configure.  |
| void | **[ToDIBPoint](com.radaee.pdf.Global#function-todibpoint)**([Matrix](com.radaee.pdf.Matrix) mat, float[] ppoint, float[] dpoint)<br>map PDF point to [DIB](com.radaee.pdf.DIB) point.  |
| void | **[ToPDFPoint](com.radaee.pdf.Global#function-topdfpoint)**([Matrix](com.radaee.pdf.Matrix) mat, float[] dpoint, float[] ppoint)<br>map [DIB](com.radaee.pdf.DIB) point to PDF point.  |
| void | **[ToDIBRect](com.radaee.pdf.Global#function-todibrect)**([Matrix](com.radaee.pdf.Matrix) mat, float[] prect, float[] drect)<br>map PDF rectangle to [DIB](com.radaee.pdf.DIB) rectangle.  |
| void | **[ToPDFRect](com.radaee.pdf.Global#function-topdfrect)**([Matrix](com.radaee.pdf.Matrix) mat, float[] drect, float[] prect)<br>map [DIB](com.radaee.pdf.DIB) rectangle to PDF rectangle.  |
| void | **[ToDIBPoint](com.radaee.pdf.Global#function-todibpoint)**(float ratio, int dib_h, float[] ppoint, float[] dpoint)<br>map PDF point to [DIB](com.radaee.pdf.DIB) point.  |
| void | **[ToPDFPoint](com.radaee.pdf.Global#function-topdfpoint)**(float ratio, int dib_h, float[] dpoint, float[] ppoint)<br>map [DIB](com.radaee.pdf.DIB) point to PDF point.  |
| void | **[ToDIBRect](com.radaee.pdf.Global#function-todibrect)**(float ratio, int dib_h, float[] prect, float[] drect)<br>map PDF rectangle to [DIB](com.radaee.pdf.DIB) rectangle.  |
| void | **[ToPDFRect](com.radaee.pdf.Global#function-topdfrect)**(float ratio, int dib_h, float[] drect, float[] prect)<br>map [DIB](com.radaee.pdf.DIB) rectangle to PDF rectangle.  |
| void | **[RemoveTmp](com.radaee.pdf.Global#function-removetmp)**()<br>remove all tmp files that generated when user click multi-media annotations.  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| String | **[mSerial](com.radaee.pdf.Global#variable-mserial)**  |
| boolean | **[g_display_pageno_on_thumbnail](com.radaee.pdf.Global#variable-g-display-pageno-on-thumbnail)**  |
| int | **[g_ink_color](com.radaee.pdf.Global#variable-g-ink-color)** <br>color for ink annotation, fully opaque color can support PDF/A1  |
| float | **[g_ink_width](com.radaee.pdf.Global#variable-g-ink-width)** <br>width for ink lines.  |
| int | **[g_sel_color](com.radaee.pdf.Global#variable-g-sel-color)** <br>selection color.  |
| boolean | **[g_use_sel_icons](com.radaee.pdf.Global#variable-g-use-sel-icons)**  |
| int | **[g_annot_transparency](com.radaee.pdf.Global#variable-g-annot-transparency)** <br>Annotation transparency color.  |
| int | **[g_find_primary_color](com.radaee.pdf.Global#variable-g-find-primary-color)** <br>find primary color.  |
| int | **[g_find_secondary_color](com.radaee.pdf.Global#variable-g-find-secondary-color)** <br>find secondary color.  |
| float | **[g_zoom_step](com.radaee.pdf.Global#variable-g-zoom-step)**  |
| float | **[g_view_zoom_level](com.radaee.pdf.Global#variable-g-view-zoom-level)** <br>can't be neg value.  |
| float | **[g_layout_zoom_level](com.radaee.pdf.Global#variable-g-layout-zoom-level)**  |
| float | **[g_layout_zoom_clip](com.radaee.pdf.Global#variable-g-layout-zoom-clip)**  |
| float | **[fling_dis](com.radaee.pdf.Global#variable-fling-dis)** <br>fling distance: 0.5-2  |
| float | **[fling_speed](com.radaee.pdf.Global#variable-fling-speed)** <br>fling speed: 0.1-0.4  |
| int | **[g_view_mode](com.radaee.pdf.Global#variable-g-view-mode)** <br>default layout/view type:   0:vertical   1:horizontal   2:scroll   3:single   4:SingleEx   5:ReFlow   6:2 page in landscape   7:vertical dual page mode with cover(opengl mode only)   8:vertical dual page mode without cover(opengl mode only) |
| int | **[g_render_quality](com.radaee.pdf.Global#variable-g-render-quality)**  |
| boolean | **[g_dark_mode](com.radaee.pdf.Global#variable-g-dark-mode)** <br>render as dark mode?  |
| String | **[tmp_path](com.radaee.pdf.Global#variable-tmp-path)** <br>temp path, able after [Init()]() invoked debug_mode, show or remove "Avail Mem" watermark save_thumb_in_cache, save pdf first page in cache storage  |
| int | **[g_thumbview_bg_color](com.radaee.pdf.Global#variable-g-thumbview-bg-color)** <br>Thumb view background color.  |
| int | **[thumbGridBgColor](com.radaee.pdf.Global#variable-thumbgridbgcolor)** <br>Thumb grid view's background color.  |
| int | **[g_thumbview_height](com.radaee.pdf.Global#variable-g-thumbview-height)** <br>Thumb view height in dp, i.e.  |
| int | **[thumbGridElementHeight](com.radaee.pdf.Global#variable-thumbgridelementheight)** <br>Thumb grid view's element height in dp, i.e.  |
| int | **[thumbGridElementGap](com.radaee.pdf.Global#variable-thumbgridelementgap)** <br>Thumb grid view's element gap (the vertical/horizontal spacing).  |
| int | **[thumbGridViewMode](com.radaee.pdf.Global#variable-thumbgridviewmode)** <br>Thumb grid view's render mode, 0:full screen 1:justify center.  |
| int | **[g_readerview_bg_color](com.radaee.pdf.Global#variable-g-readerview-bg-color)** <br>Reader view background color.  |
| int | **[g_navigation_mode](com.radaee.pdf.Global#variable-g-navigation-mode)** <br>navigation mode, 0:thumbnail view 1:seekbar view  |
| boolean | **[debug_mode](com.radaee.pdf.Global#variable-debug-mode)**  |
| boolean | **[g_highlight_annotation](com.radaee.pdf.Global#variable-g-highlight-annotation)**  |
| boolean | **[g_save_thumb_in_cache](com.radaee.pdf.Global#variable-g-save-thumb-in-cache)**  |
| boolean | **[g_layout_rtol](com.radaee.pdf.Global#variable-g-layout-rtol)**  |
| boolean | **[g_sel_rtol](com.radaee.pdf.Global#variable-g-sel-rtol)**  |
| boolean | **[g_cache_enable](com.radaee.pdf.Global#variable-g-cache-enable)**  |
| int | **[g_annot_highlight_clr](com.radaee.pdf.Global#variable-g-annot-highlight-clr)**  |
| int | **[g_annot_underline_clr](com.radaee.pdf.Global#variable-g-annot-underline-clr)**  |
| int | **[g_annot_strikeout_clr](com.radaee.pdf.Global#variable-g-annot-strikeout-clr)**  |
| int | **[g_annot_squiggle_clr](com.radaee.pdf.Global#variable-g-annot-squiggle-clr)**  |
| int | **[gridview_icon_color](com.radaee.pdf.Global#variable-gridview-icon-color)**  |
| int | **[toolbar_icon_color](com.radaee.pdf.Global#variable-toolbar-icon-color)**  |
| int | **[toolbar_bg_color](com.radaee.pdf.Global#variable-toolbar-bg-color)**  |
| boolean | **[g_hand_signature](com.radaee.pdf.Global#variable-g-hand-signature)**  |
| boolean | **[g_fake_sign](com.radaee.pdf.Global#variable-g-fake-sign)**  |
| boolean | **[g_exec_js](com.radaee.pdf.Global#variable-g-exec-js)**  |
| String | **[g_annot_def_author](com.radaee.pdf.Global#variable-g-annot-def-author)**  |
| boolean | **[g_annot_lock](com.radaee.pdf.Global#variable-g-annot-lock)**  |
| boolean | **[g_annot_readonly](com.radaee.pdf.Global#variable-g-annot-readonly)**  |
| boolean | **[g_auto_launch_link](com.radaee.pdf.Global#variable-g-auto-launch-link)** <br>if true the link action will be performed immediately otherwise the user must click on the play button  |
| float | **[g_rect_annot_width](com.radaee.pdf.Global#variable-g-rect-annot-width)** <br>Annot Rect params, fully opaque color can support PDF/A1.  |
| int | **[g_rect_annot_color](com.radaee.pdf.Global#variable-g-rect-annot-color)**  |
| int | **[g_rect_annot_fill_color](com.radaee.pdf.Global#variable-g-rect-annot-fill-color)**  |
| float | **[g_oval_annot_width](com.radaee.pdf.Global#variable-g-oval-annot-width)** <br>Annot Ellipse params, fully opaque color can support PDF/A1.  |
| int | **[g_oval_annot_color](com.radaee.pdf.Global#variable-g-oval-annot-color)**  |
| int | **[g_oval_annot_fill_color](com.radaee.pdf.Global#variable-g-oval-annot-fill-color)**  |
| float | **[g_line_annot_width](com.radaee.pdf.Global#variable-g-line-annot-width)** <br>Annot Line params, fully opaque color can support PDF/A1.  |
| int | **[g_line_annot_style1](com.radaee.pdf.Global#variable-g-line-annot-style1)**  |
| int | **[g_line_annot_style2](com.radaee.pdf.Global#variable-g-line-annot-style2)**  |
| int | **[g_line_annot_color](com.radaee.pdf.Global#variable-g-line-annot-color)**  |
| int | **[g_line_annot_fill_color](com.radaee.pdf.Global#variable-g-line-annot-fill-color)**  |
| boolean | **[g_auto_scale](com.radaee.pdf.Global#variable-g-auto-scale)**  |
| boolean | **[g_auto_save_doc](com.radaee.pdf.Global#variable-g-auto-save-doc)** <br>Enables automatic save.  |
| boolean | **[g_match_whole_word](com.radaee.pdf.Global#variable-g-match-whole-word)** <br>Enables 'whole word' matching.  |
| boolean | **[g_case_sensitive](com.radaee.pdf.Global#variable-g-case-sensitive)** <br>Enables case-sensitive search.  |
| boolean | **[g_zoomed_stop_on_boundaries](com.radaee.pdf.Global#variable-g-zoomed-stop-on-boundaries)**  |

## Detailed Description

```java
public class com.radaee.pdf.Global;
```

class for [Global]() setting. 

**Author**: RadaeePDF.com 

**Version**: 3.65.8 
## Public Functions Documentation

### function sqrtf

```java
public static native float sqrtf(
    float v
)
```


### function setDither16Grays

```java
public static native boolean setDither16Grays(
    int[] vals
)
```


### function dither16Grays

```java
public static native boolean dither16Grays(
    Bitmap bitmap
)
```


### function invertBmp

```java
public static native boolean invertBmp(
    Bitmap bitmap
)
```


### function hideAnnots

```java
public static native void hideAnnots(
    boolean hide
)
```

hide all annotations when render pages? 

**Parameters**: 

  * **hide** true to hide, false to show. 


### function drawAnnotIcon

```java
public static native boolean drawAnnotIcon(
    int annot_type,
    int icon,
    Bitmap bitmap
)
```

draw icon to Bitmap object 

**Parameters**: 

  * **annot_type** 1(text note) or 17(file attachment) 
  * **icon** same as Annotation.GetIcon() 
  * **bitmap** Bitmap object 


**Return**: true or false. 

### function DrawScroll

```java
public static void DrawScroll(
    Bitmap bmp,
    DIB dib1,
    DIB dib2,
    int x,
    int y,
    int style,
    int back_side_clr
)
```

deprecated, not used for developer any more, referenced form deprecated class. 

### function setAnnotTransparency

```java
public static native void setAnnotTransparency(
    int color
)
```

set annotation transparency color. 

**Parameters**: 

  * **color** formated as 0xAARRGGBBin 




 default value: 0x200040FF


### function Init

```java
public static boolean Init(
    ContextWrapper act
)
```

global initialize function. 

**Parameters**: 

  * **act** Context object must derived from CoontextWrapper, native get package name from this Activity, and then check package name. 


**Return**: true or false 

it load JNI library and write some data to memory. 


setAnnotFont("DroidSansFallback") &&


### function default_config

```java
public static void default_config()
```

reset to default configure. 

### function ToDIBPoint

```java
public static void ToDIBPoint(
    Matrix mat,
    float[] ppoint,
    float[] dpoint
)
```

map PDF point to [DIB](com.radaee.pdf.DIB) point. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) object defined scale, rotate, tranlate operations. 
  * **ppoint** input point in PDF coordinate system. [x, y] 
  * **dpoint** output point in [DIB](com.radaee.pdf.DIB) coordinate system. [x, y] 


### function ToPDFPoint

```java
public static void ToPDFPoint(
    Matrix mat,
    float[] dpoint,
    float[] ppoint
)
```

map [DIB](com.radaee.pdf.DIB) point to PDF point. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) object defined scale, rotate, tranlate operations. 
  * **dpoint** input point in [DIB](com.radaee.pdf.DIB) coordinate system. [x, y] 
  * **ppoint** output point in PDF coordinate system. [x, y] 


### function ToDIBRect

```java
public static void ToDIBRect(
    Matrix mat,
    float[] prect,
    float[] drect
)
```

map PDF rectangle to [DIB](com.radaee.pdf.DIB) rectangle. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) object defined scale, rotate, tranlate operations. 
  * **prect** input rect in PDF coordinate system. [left, top, right, bottom] 
  * **drect** output rect in [DIB](com.radaee.pdf.DIB) coordinate system. [left, top, right, bottom] 


### function ToPDFRect

```java
public static void ToPDFRect(
    Matrix mat,
    float[] drect,
    float[] prect
)
```

map [DIB](com.radaee.pdf.DIB) rectangle to PDF rectangle. 

**Parameters**: 

  * **mat** [Matrix](com.radaee.pdf.Matrix) object defined scale, rotate, tranlate operations. 
  * **drect** input rect in [DIB](com.radaee.pdf.DIB) coordinate system. [left, top, right, bottom] 
  * **prect** output rect in PDF coordinate system. [left, top, right, bottom] 


### function ToDIBPoint

```java
public static void ToDIBPoint(
    float ratio,
    int dib_h,
    float[] ppoint,
    float[] dpoint
)
```

map PDF point to [DIB](com.radaee.pdf.DIB) point. 

**Parameters**: 

  * **ratio** scale value apply to page rendering. 
  * **dib_h** height of render bitmap. 
  * **ppoint** input point in PDF coordinate system. [x, y] 
  * **dpoint** output point in [DIB](com.radaee.pdf.DIB) coordinate system. [x, y] 


### function ToPDFPoint

```java
public static void ToPDFPoint(
    float ratio,
    int dib_h,
    float[] dpoint,
    float[] ppoint
)
```

map [DIB](com.radaee.pdf.DIB) point to PDF point. 

**Parameters**: 

  * **ratio** scale value apply to page rendering. 
  * **dib_h** height of render bitmap. 
  * **dpoint** input point in [DIB](com.radaee.pdf.DIB) coordinate system. [x, y] 
  * **ppoint** output point in PDF coordinate system. [x, y] 


### function ToDIBRect

```java
public static void ToDIBRect(
    float ratio,
    int dib_h,
    float[] prect,
    float[] drect
)
```

map PDF rectangle to [DIB](com.radaee.pdf.DIB) rectangle. 

**Parameters**: 

  * **ratio** scale value apply to page rendering. 
  * **dib_h** height of render bitmap. 
  * **prect** input rect in PDF coordinate system. [left, top, right, bottom] 
  * **drect** output rect in [DIB](com.radaee.pdf.DIB) coordinate system. [left, top, right, bottom] 


### function ToPDFRect

```java
public static void ToPDFRect(
    float ratio,
    int dib_h,
    float[] drect,
    float[] prect
)
```

map [DIB](com.radaee.pdf.DIB) rectangle to PDF rectangle. 

**Parameters**: 

  * **ratio** scale value apply to page rendering. 
  * **dib_h** height of render bitmap. 
  * **drect** input rect in [DIB](com.radaee.pdf.DIB) coordinate system. [left, top, right, bottom] 
  * **prect** output rect in PDF coordinate system. [left, top, right, bottom] 


### function RemoveTmp

```java
public static void RemoveTmp()
```

remove all tmp files that generated when user click multi-media annotations. 

## Public Attributes Documentation

### variable mSerial

```java
static String mSerial = "787C0A1F178329A65007B62F2A8C2CC8128123275F69F444E768B369628DF6E6A5F93058CE87D3FCA4052B815890AAA1";
```


### variable g_display_pageno_on_thumbnail

```java
static boolean g_display_pageno_on_thumbnail = true;
```


### variable g_ink_color

```java
static int g_ink_color = 0xff404040;
```

color for ink annotation, fully opaque color can support PDF/A1 

### variable g_ink_width

```java
static float g_ink_width = 4;
```

width for ink lines. 

### variable g_sel_color

```java
static int g_sel_color = 0x400000C0;
```

selection color. 

### variable g_use_sel_icons

```java
static boolean g_use_sel_icons = true;
```


### variable g_annot_transparency

```java
static int g_annot_transparency = 0x200040FF;
```

Annotation transparency color. 

### variable g_find_primary_color

```java
static int g_find_primary_color = 0x400000FF;
```

find primary color. 

### variable g_find_secondary_color

```java
static int g_find_secondary_color = 0x40404040;
```

find secondary color. 

### variable g_zoom_step

```java
static float g_zoom_step = 1;
```


### variable g_view_zoom_level

```java
static float g_view_zoom_level = 3;
```

can't be neg value. 

15 means 15x(fit screen scale) zooming. Starting from version 3.12beta2 (which introduces enhancements in transparency composing and color blending) we recommend using 11 as the max level, higher levels will reduce performance 


### variable g_layout_zoom_level

```java
static float g_layout_zoom_level = 11;
```


### variable g_layout_zoom_clip

```java
static float g_layout_zoom_clip = 2.5f;
```


### variable fling_dis

```java
static float fling_dis = 1.0f;
```

fling distance: 0.5-2 

### variable fling_speed

```java
static float fling_speed = 0.2f;
```

fling speed: 0.1-0.4 

### variable g_view_mode

```java
static int g_view_mode = 0;
```

default layout/view type:   0:vertical   1:horizontal   2:scroll   3:single   4:SingleEx   5:ReFlow   6:2 page in landscape   7:vertical dual page mode with cover(opengl mode only)   8:vertical dual page mode without cover(opengl mode only)

### variable g_render_quality

```java
static int g_render_quality = 2;
```


### variable g_dark_mode

```java
static boolean g_dark_mode = false;
```

render as dark mode? 

### variable tmp_path

```java
static String tmp_path = null;
```

temp path, able after [Init()]() invoked debug_mode, show or remove "Avail Mem" watermark save_thumb_in_cache, save pdf first page in cache storage 

### variable g_thumbview_bg_color

```java
static int g_thumbview_bg_color = 0x40CCCCCC;
```

Thumb view background color. 

### variable thumbGridBgColor

```java
static int thumbGridBgColor = 0xFFCCCCCC;
```

Thumb grid view's background color. 

### variable g_thumbview_height

```java
static int g_thumbview_height = 100;
```

Thumb view height in dp, i.e. 

100 = 100dp 


### variable thumbGridElementHeight

```java
static int thumbGridElementHeight = 150;
```

Thumb grid view's element height in dp, i.e. 

100 = 100dp 


### variable thumbGridElementGap

```java
static int thumbGridElementGap = 10;
```

Thumb grid view's element gap (the vertical/horizontal spacing). 

### variable thumbGridViewMode

```java
static int thumbGridViewMode = 0;
```

Thumb grid view's render mode, 0:full screen 1:justify center. 

### variable g_readerview_bg_color

```java
static int g_readerview_bg_color = 0xFFCCCCCC;
```

Reader view background color. 

### variable g_navigation_mode

```java
static int g_navigation_mode = 1;
```

navigation mode, 0:thumbnail view 1:seekbar view 

### variable debug_mode

```java
static boolean debug_mode = false;
```


### variable g_highlight_annotation

```java
static boolean g_highlight_annotation = true;
```


### variable g_save_thumb_in_cache

```java
static boolean g_save_thumb_in_cache = true;
```


### variable g_layout_rtol

```java
static boolean g_layout_rtol = false;
```


### variable g_sel_rtol

```java
static boolean g_sel_rtol = false;
```


### variable g_cache_enable

```java
static boolean g_cache_enable = true;
```


### variable g_annot_highlight_clr

```java
static int g_annot_highlight_clr = 0xFFFFFF00;
```


### variable g_annot_underline_clr

```java
static int g_annot_underline_clr = 0xFF0000C0;
```


### variable g_annot_strikeout_clr

```java
static int g_annot_strikeout_clr = 0xFFC00000;
```


### variable g_annot_squiggle_clr

```java
static int g_annot_squiggle_clr = 0xFF00C000;
```


### variable gridview_icon_color

```java
static int gridview_icon_color = 0xFFFF9040;
```


### variable toolbar_icon_color

```java
static int toolbar_icon_color = 0xFFFF9040;
```


### variable toolbar_bg_color

```java
static int toolbar_bg_color = 0xFF202020;
```


### variable g_hand_signature

```java
static boolean g_hand_signature = true;
```


### variable g_fake_sign

```java
static boolean g_fake_sign = false;
```


### variable g_exec_js

```java
static boolean g_exec_js = true;
```


### variable g_annot_def_author

```java
static String g_annot_def_author;
```


### variable g_annot_lock

```java
static boolean g_annot_lock = true;
```


### variable g_annot_readonly

```java
static boolean g_annot_readonly = true;
```


### variable g_auto_launch_link

```java
static boolean g_auto_launch_link = true;
```

if true the link action will be performed immediately otherwise the user must click on the play button 

### variable g_rect_annot_width

```java
static float g_rect_annot_width = 3;
```

Annot Rect params, fully opaque color can support PDF/A1. 

### variable g_rect_annot_color

```java
static int g_rect_annot_color = 0xFFFF0000;
```


### variable g_rect_annot_fill_color

```java
static int g_rect_annot_fill_color = 0xFF0000FF;
```


### variable g_oval_annot_width

```java
static float g_oval_annot_width = 3;
```

Annot Ellipse params, fully opaque color can support PDF/A1. 

### variable g_oval_annot_color

```java
static int g_oval_annot_color = 0xFFFF0000;
```


### variable g_oval_annot_fill_color

```java
static int g_oval_annot_fill_color = 0xFF0000FF;
```


### variable g_line_annot_width

```java
static float g_line_annot_width = 3;
```

Annot Line params, fully opaque color can support PDF/A1. 

### variable g_line_annot_style1

```java
static int g_line_annot_style1 = 1;
```


### variable g_line_annot_style2

```java
static int g_line_annot_style2 = 0;
```


### variable g_line_annot_color

```java
static int g_line_annot_color = 0xFFFF0000;
```


### variable g_line_annot_fill_color

```java
static int g_line_annot_fill_color = 0xFF0000FF;
```


### variable g_auto_scale

```java
static boolean g_auto_scale = false;
```


### variable g_auto_save_doc

```java
static boolean g_auto_save_doc = false;
```

Enables automatic save. 

### variable g_match_whole_word

```java
static boolean g_match_whole_word = false;
```

Enables 'whole word' matching. 

### variable g_case_sensitive

```java
static boolean g_case_sensitive = false;
```

Enables case-sensitive search. 

### variable g_zoomed_stop_on_boundaries

```java
static boolean g_zoomed_stop_on_boundaries = false;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
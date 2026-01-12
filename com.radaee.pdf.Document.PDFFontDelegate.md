---
title: com.radaee.pdf.Document.PDFFontDelegate

---

# com.radaee.pdf.Document.PDFFontDelegate





## Public Functions

|                | Name           |
| -------------- | -------------- |
| String | **[GetExtFont](com.radaee.pdf.Document.PDFFontDelegate#function-getextfont)**(String collection, String fname, int flag, int[] ret_flags)<br>font delegate, invoked when the Font not found in FontList.g  |

## Public Functions Documentation

### function GetExtFont

```java
public String GetExtFont(
    String collection,
    String fname,
    int flag,
    int[] ret_flags
)
```

font delegate, invoked when the Font not found in FontList.g 

**Parameters**: 

  * **collection** like: "", "GB1", "CNS1", and so on. 
  * **fname** font name that not found in native library. 
  * **flag** flag&1 means fixed width font, flag&2 means vertical writing. 
  * **ret_flags** 1 element int array for output values:

 (ret_flag[0]>>8) is the index of face in Font File(TTC file may has many faces, TTF file just pass 0).

 (ret_flag[0]&1) tell native library to apply bold effect by program.

 (ret_flag[0]&2) tell native library to apply italic effect by program.


**Return**: full path name to font file, or null if using native default font. 

-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
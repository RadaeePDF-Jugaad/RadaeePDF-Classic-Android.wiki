---
title: com.radaee.pdf.Document.PDFJSDelegate

---

# com.radaee.pdf.Document.PDFJSDelegate





Inherited by [com.radaee.reader.PDFJSTestAct.PDFMyDel](com.radaee.reader.PDFJSTestAct.PDFMyDel)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[OnConsole](com.radaee.pdf.Document.PDFJSDelegate#function-onconsole)**(int cmd, String para)<br>console command  |
| int | **[OnAlert](com.radaee.pdf.Document.PDFJSDelegate#function-onalert)**(int btn, String msg, String title)<br>show a alert dialog on screen.  |
| boolean | **[OnDocClose](com.radaee.pdf.Document.PDFJSDelegate#function-ondocclose)**()<br>callback when document closed.  |
| String | **[OnTmpFile](com.radaee.pdf.Document.PDFJSDelegate#function-ontmpfile)**()<br>generate a tmp file name that JS needed in background.  |
| void | **[OnUncaughtException](com.radaee.pdf.Document.PDFJSDelegate#function-onuncaughtexception)**(int code, String msg)<br>callback when an Uncaught exception appears.  |

## Public Functions Documentation

### function OnConsole

```java
public void OnConsole(
    int cmd,
    String para
)
```

console command 

**Parameters**: 

  * **cmd** 0: clear console.

 1: hide console.

 2: print line on sonsole.

 3: show console. 
  * **para** only valid when cmd == 2; 


### function OnAlert

```java
public int OnAlert(
    int btn,
    String msg,
    String title
)
```

show a alert dialog on screen. 

**Parameters**: 

  * **btn** buttons show on dialog.

 0: OK

 1: OK, Cancel

 2: Yes, No

 3: Yes, No, Cancel
  * **msg** message to be show.. 
  * **title** title to be show. 


**Return**: which button user clicked? values as below:

 1:OK

 2:Cancel

 3:No

 4:Yes

### function OnDocClose

```java
public boolean OnDocClose()
```

callback when document closed. 

**Return**: true is the [Document](com.radaee.pdf.Document) object need save, otherwise false. 

### function OnTmpFile

```java
public String OnTmpFile()
```

generate a tmp file name that JS needed in background. 

**Return**: absolute path to temp path generated. 

### function OnUncaughtException

```java
public void OnUncaughtException(
    int code,
    String msg
)
```

callback when an Uncaught exception appears. 

**Parameters**: 

  * **code** error code. 
  * **msg** error message. 


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
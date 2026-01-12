---
title: com.radaee.pdf.Sign
summary: Created by lyz on 2017/6/3. 

---

# com.radaee.pdf.Sign



Created by lyz on 2017/6/3. 

## Public Functions

|                | Name           |
| -------------- | -------------- |
| String | **[GetIssue](com.radaee.pdf.Sign#function-getissue)**() |
| String | **[GetSubject](com.radaee.pdf.Sign#function-getsubject)**() |
| long | **[GetVersion](com.radaee.pdf.Sign#function-getversion)**() |
| String | **[GetName](com.radaee.pdf.Sign#function-getname)**()<br>get signer name.  |
| String | **[GetLocation](com.radaee.pdf.Sign#function-getlocation)**()<br>sign location.  |
| String | **[GetReason](com.radaee.pdf.Sign#function-getreason)**()<br>sign reason  |
| String | **[GetContact](com.radaee.pdf.Sign#function-getcontact)**()<br>sign contact string  |
| String | **[GetModDateTime](com.radaee.pdf.Sign#function-getmoddatetime)**()<br>sign date time  |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| long | **[m_hand](com.radaee.pdf.Sign#variable-m-hand)**  |

## Public Functions Documentation

### function GetIssue

```java
public String GetIssue()
```


### function GetSubject

```java
public String GetSubject()
```


### function GetVersion

```java
public long GetVersion()
```


### function GetName

```java
public String GetName()
```

get signer name. 

**Return**: name string. 

### function GetLocation

```java
public String GetLocation()
```

sign location. 

**Return**: location description. 

### function GetReason

```java
public String GetReason()
```

sign reason 

**Return**: reason string 

### function GetContact

```java
public String GetContact()
```

sign contact string 

**Return**: contact address or phone. 

### function GetModDateTime

```java
public String GetModDateTime()
```

sign date time 

**Return**: date time. 

## Protected Attributes Documentation

### variable m_hand

```java
long m_hand;
```


-------------------------------

Updated on 2026-01-12 at 15:21:15 +0100
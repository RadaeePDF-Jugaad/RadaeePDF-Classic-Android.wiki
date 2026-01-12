---
title: com.radaee.util.RDRecentView

---

# com.radaee.util.RDRecentView





Inherits from ListView

## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[OnRecentListener](com.radaee.util.RDRecentView.OnRecentListener)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDRecentView](com.radaee.util.RDRecentView#function-rdrecentview)**(Context context, AttributeSet attrs) |
| void | **[OpenRecent](com.radaee.util.RDRecentView#function-openrecent)**([RDLockerSet](com.radaee.util.RDLockerSet) lset, [OnRecentListener](com.radaee.util.RDRecentView.OnRecentListener) listener) |
| void | **[Remove](com.radaee.util.RDRecentView#function-remove)**([RDRecentItem](com.radaee.util.RDRecentItem) item) |
| void | **[Clear](com.radaee.util.RDRecentView#function-clear)**() |
| void | **[Update](com.radaee.util.RDRecentView#function-update)**() |
| void | **[Close](com.radaee.util.RDRecentView#function-close)**() |
| boolean | **[IsEmpty](com.radaee.util.RDRecentView#function-isempty)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[onAttachedToWindow](com.radaee.util.RDRecentView#function-onattachedtowindow)**() |

## Public Functions Documentation

### function RDRecentView

```java
public RDRecentView(
    Context context,
    AttributeSet attrs
)
```


### function OpenRecent

```java
public void OpenRecent(
    RDLockerSet lset,
    OnRecentListener listener
)
```


### function Remove

```java
public void Remove(
    RDRecentItem item
)
```


### function Clear

```java
public void Clear()
```


### function Update

```java
public void Update()
```


### function Close

```java
public void Close()
```


### function IsEmpty

```java
public boolean IsEmpty()
```


## Protected Functions Documentation

### function onAttachedToWindow

```java
protected void onAttachedToWindow()
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
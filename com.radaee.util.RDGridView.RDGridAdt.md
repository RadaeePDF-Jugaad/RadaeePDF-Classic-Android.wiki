---
title: com.radaee.util.RDGridView.RDGridAdt

---

# com.radaee.util.RDGridView.RDGridAdt





Inherits from RecyclerView.Adapter

## Public Classes

|                | Name           |
| -------------- | -------------- |
| interface | **[OnGridListener](com.radaee.util.RDGridView.RDGridAdt.OnGridListener)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| RecyclerView.ViewHolder | **[onCreateViewHolder](com.radaee.util.RDGridView.RDGridAdt#function-oncreateviewholder)**(@NonNull ViewGroup parent, int viewType)<br>new instance of holder.  |
| void | **[onBindViewHolder](com.radaee.util.RDGridView.RDGridAdt#function-onbindviewholder)**(@NonNull RecyclerView.ViewHolder holder, int position)<br>assign data to holder  |
| int | **[getItemCount](com.radaee.util.RDGridView.RDGridAdt#function-getitemcount)**() |
| void | **[RDRemove](com.radaee.util.RDGridView.RDGridAdt#function-rdremove)**(int pos) |
| void | **[RDSetRoot](com.radaee.util.RDGridView.RDGridAdt#function-rdsetroot)**(String path) |
| void | **[RDGotoSubDir](com.radaee.util.RDGridView.RDGridAdt#function-rdgotosubdir)**(String subdir) |
| void | **[RDRefresh](com.radaee.util.RDGridView.RDGridAdt#function-rdrefresh)**() |
| void | **[RDGoUp](com.radaee.util.RDGridView.RDGridAdt#function-rdgoup)**() |
| String | **[RDGetPath](com.radaee.util.RDGridView.RDGridAdt#function-rdgetpath)**() |
| void | **[RDClose](com.radaee.util.RDGridView.RDGridAdt#function-rdclose)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDGridAdt](com.radaee.util.RDGridView.RDGridAdt#function-rdgridadt)**(Context ctx) |
| void | **[RDSetListener](com.radaee.util.RDGridView.RDGridAdt#function-rdsetlistener)**([OnGridListener](com.radaee.util.RDGridView.RDGridAdt.OnGridListener) listener, [RDLockerSet](com.radaee.util.RDLockerSet) lset) |

## Public Functions Documentation

### function onCreateViewHolder

```java
public RecyclerView.ViewHolder onCreateViewHolder(
    @NonNull ViewGroup parent,
    int viewType
)
```

new instance of holder. 

**Parameters**: 

  * **parent** 
  * **viewType** 


**Return**: 

### function onBindViewHolder

```java
public void onBindViewHolder(
    @NonNull RecyclerView.ViewHolder holder,
    int position
)
```

assign data to holder 

**Parameters**: 

  * **holder** destination data object 
  * **position** index 


### function getItemCount

```java
public int getItemCount()
```


### function RDRemove

```java
public void RDRemove(
    int pos
)
```


### function RDSetRoot

```java
public void RDSetRoot(
    String path
)
```


### function RDGotoSubDir

```java
public void RDGotoSubDir(
    String subdir
)
```


### function RDRefresh

```java
public void RDRefresh()
```


### function RDGoUp

```java
public void RDGoUp()
```


### function RDGetPath

```java
public String RDGetPath()
```


### function RDClose

```java
public void RDClose()
```


## Protected Functions Documentation

### function RDGridAdt

```java
protected RDGridAdt(
    Context ctx
)
```


### function RDSetListener

```java
protected void RDSetListener(
    OnGridListener listener,
    RDLockerSet lset
)
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
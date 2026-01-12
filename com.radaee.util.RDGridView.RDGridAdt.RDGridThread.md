---
title: com.radaee.util.RDGridView.RDGridAdt.RDGridThread

---

# com.radaee.util.RDGridView.RDGridAdt.RDGridThread





Inherits from Thread

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[start](com.radaee.util.RDGridView.RDGridAdt.RDGridThread#function-start)**() |
| void | **[run](com.radaee.util.RDGridView.RDGridAdt.RDGridThread#function-run)**() |
| synchronized void | **[destroy](com.radaee.util.RDGridView.RDGridAdt.RDGridThread#function-destroy)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDGridThread](com.radaee.util.RDGridView.RDGridAdt.RDGridThread#function-rdgridthread)**(Handler hand_ui) |
| synchronized void | **[start_render](com.radaee.util.RDGridView.RDGridAdt.RDGridThread#function-start-render)**([RDGridItem](com.radaee.util.RDGridItem) item) |
| synchronized void | **[clear_tasks](com.radaee.util.RDGridView.RDGridAdt.RDGridThread#function-clear-tasks)**() |

## Public Functions Documentation

### function start

```java
public void start()
```


### function run

```java
public void run()
```


### function destroy

```java
public synchronized void destroy()
```


## Protected Functions Documentation

### function RDGridThread

```java
protected RDGridThread(
    Handler hand_ui
)
```


### function start_render

```java
protected synchronized void start_render(
    RDGridItem item
)
```


### function clear_tasks

```java
protected synchronized void clear_tasks()
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
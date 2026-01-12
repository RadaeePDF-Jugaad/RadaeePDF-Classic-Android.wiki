---
title: com.radaee.util.BookmarkHandler

---

# com.radaee.util.BookmarkHandler





## Public Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Bookmark](com.radaee.util.BookmarkHandler.Bookmark)**  |
| enum | **[BookmarkStatus](com.radaee.util.BookmarkHandler.BookmarkStatus)**  |
| interface | **[BookmarkListener](com.radaee.util.BookmarkHandler.BookmarkListener)**  |
| class | **[BookmarkAdapter](com.radaee.util.BookmarkHandler.BookmarkAdapter)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| String | **[getDbPath](com.radaee.util.BookmarkHandler#function-getdbpath)**() |
| void | **[setDbPath](com.radaee.util.BookmarkHandler#function-setdbpath)**(String path) |
| [BookmarkStatus](com.radaee.util.BookmarkHandler.BookmarkStatus) | **[addToBookmarks](com.radaee.util.BookmarkHandler#function-addtobookmarks)**(String pdfPath, int page, String label) |
| [BookmarkStatus](com.radaee.util.BookmarkHandler.BookmarkStatus) | **[addToBookmarks](com.radaee.util.BookmarkHandler#function-addtobookmarks)**(String pdfPath, [Bookmark](com.radaee.util.BookmarkHandler.Bookmark) bookmark) |
| boolean | **[removeBookmark](com.radaee.util.BookmarkHandler#function-removebookmark)**(int page, String pdfPath) |
| boolean | **[removeBookmark](com.radaee.util.BookmarkHandler#function-removebookmark)**([Bookmark](com.radaee.util.BookmarkHandler.Bookmark) bookmark, String pdfPath) |
| void | **[showBookmarks](com.radaee.util.BookmarkHandler#function-showbookmarks)**(final Context mContext, final String pdfPath, final [BookmarkListener](com.radaee.util.BookmarkHandler.BookmarkListener) bookmarkListener) |
| List< [Bookmark](com.radaee.util.BookmarkHandler.Bookmark) > | **[getBookmarks](com.radaee.util.BookmarkHandler#function-getbookmarks)**(String pdfPath) |
| String | **[getBookmarksAsJson](com.radaee.util.BookmarkHandler#function-getbookmarksasjson)**(String pdfPath) |

## Public Functions Documentation

### function getDbPath

```java
public static String getDbPath()
```


### function setDbPath

```java
public static void setDbPath(
    String path
)
```


### function addToBookmarks

```java
public static BookmarkStatus addToBookmarks(
    String pdfPath,
    int page,
    String label
)
```


### function addToBookmarks

```java
public static BookmarkStatus addToBookmarks(
    String pdfPath,
    Bookmark bookmark
)
```


### function removeBookmark

```java
public static boolean removeBookmark(
    int page,
    String pdfPath
)
```


### function removeBookmark

```java
public static boolean removeBookmark(
    Bookmark bookmark,
    String pdfPath
)
```


### function showBookmarks

```java
public static void showBookmarks(
    final Context mContext,
    final String pdfPath,
    final BookmarkListener bookmarkListener
)
```


### function getBookmarks

```java
public static List< Bookmark > getBookmarks(
    String pdfPath
)
```


### function getBookmarksAsJson

```java
public static String getBookmarksAsJson(
    String pdfPath
)
```


-------------------------------

Updated on 2026-01-12 at 15:21:16 +0100
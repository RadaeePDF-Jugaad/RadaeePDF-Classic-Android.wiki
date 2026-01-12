# RadaeePDF Classic Android SDK Documentation

Welcome to the **RadaeePDF Classic Android SDK** documentation.

## 📚 Quick Navigation

| Section | Description |
|---------|-------------|
| [Classes](index_classes) | All classes in the SDK |
| [Namespaces](index_namespaces) | Package structure |

## 🔧 Main Components

### Core PDF Classes
- [Document](com.radaee.pdf.Document) - Main PDF Document class
- [Page](com.radaee.pdf.Page) - Page operations
- [Global](com.radaee.pdf.Global) - Global SDK settings

### Viewing Components
- [PDFLayoutView](com.radaee.reader.PDFLayoutView) - Advanced PDF View with layout support
- [PDFView](com.radaee.view.PDFView) - Base view class
- [PDFReader](com.radaee.reader.PDFReader) - Reader implementation (if applicable)

### UI Activities
- [PDFViewAct](com.radaee.reader.PDFViewAct) - Standard PDF Reader Activity
- [PDFMainAct](com.radaee.reader.PDFMainAct) - Main Activity with file browser

### UI Modules
- [UIAnnotMenu](com.radaee.annotui.UIAnnotMenu) - Annotation Menu
- [UIAnnotDlg](com.radaee.annotui.UIAnnotDlg) - Annotation Dialogs

## 📦 Packages

| Package | Description |
|-----------|-------------|
| `com.radaee.pdf` | Core PDF native wrappers |
| `com.radaee.view` | Rendering and OpenGL views |
| `com.radaee.reader` | High-level Reader components and Activities |
| `com.radaee.util` | Utilities and Helpers |
| `com.radaee.annotui` | Annotation UI widgets |

## 📖 Getting Started

1. Initialize Global: `Global.Init(context)`
2. Open Document: `val doc = Document(); doc.Open(path, password)`
3. Use `PDFLayoutView` to display the document.

---

*Generated for RadaeePDF Classic Android*

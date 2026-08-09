# Violet UML Editor — Codebase (Mermaid Diagrams)

> **Source**: `com.horstmann.violet:parent:1.0.0-SNAPSHOT`
> **Application version**: `2.3.2-SNAPSHOT`
> **Java**: 17 (release 17)
> **Build**: Maven 3 multi-module, Spring Boot Shade → uber-JAR
> **License**: GPLv2+

---

## 1. Project Overview

Violet is a UML diagram editor supporting six diagram types: **class**, **sequence**, **activity**, **state**, **object**, and **use case**. The runtime is a Swing desktop application (or a CheerpJ-compiled web build). New diagram types are added as **plug-ins** discovered through `java.util.ServiceLoader`.

The code is split into three concentric layers:

1. **`violet-framework`** — core: graph model, DI (`Manioc`), SPI plugin loader, persistence, theming, Swing extensions, workspace shell, and the 34-class behavior chain.
2. **`violetplugin-*`** (×6) — diagram-specific implementations of `IDiagramPlugin`. Each ships its own `Graph`, `*Node`s, `*Edge`s, and a `META-INF/services/...IDiagramPlugin` registration.
3. **`violetproduct-*`** (×6) — packaging products (fat-JAR, `.exe`, `.deb`, Eclipse plugin, JNLP, RPM).

---

## 2. Module Layout & Maven Dependency Graph

```mermaid
graph TD
  Parent["parent POM<br/>com.horstmann.violet:parent:1.0.0-SNAPSHOT"]

  subgraph Core["Core"]
    FW["violet-framework<br/><i>jar — host</i>"]
  end

  subgraph Plugins["Diagram Plugins (×6, SPI)"]
    P1["violetplugin-classdiagram<br/>.class.violet.html"]
    P2["violetplugin-sequencediagram<br/>.seq.violet.html"]
    P3["violetplugin-activitydiagram<br/>.activity.violet.html"]
    P4["violetplugin-statediagram<br/>.state.violet.html"]
    P5["violetplugin-objectdiagram<br/>.object.violet.html"]
    P6["violetplugin-usecasediagram<br/>.ucase.violet.html"]
  end

  subgraph Products["Products"]
    Swing["violetproduct-swing<br/><i>uber-JAR + Main-Class</i>"]
    Exe["violetproduct-exe<br/><i>launch4j + jsign</i>"]
    Deb["violetproduct-deb<br/><i>jdeb</i>"]
  end

  subgraph Orphans["Orphan / Disabled (not in parent POM)"]
    Ecl["violetproduct-eclipseplugin<br/><i>Eclipse plugin</i>"]
    Jnlp["violetproduct-jnlp<br/><i>Java Web Start</i>"]
    Rpm["violetproduct-rpm<br/><i>commented out</i>"]
  end

  Parent --> FW
  Parent --> P1 & P2 & P3 & P4 & P5 & P6
  Parent --> Swing
  Parent --> Exe
  Parent --> Deb

  P1 & P2 & P3 & P4 & P5 & P6 --> FW
  Swing --> FW
  Swing --> P1 & P2 & P3 & P4 & P5 & P6
  Exe --> Swing
  Deb --> Swing

  Ecl --> Swing
  Jnlp --> Swing
  Rpm --> Swing

  classDef orphan fill:#ddd,stroke:#888,color:#333,stroke-dasharray:5 5;
  Ecl:::orphan
  Jnlp:::orphan
  Rpm:::orphan
```

> **Note**: the `META-INF/services/com.horstmann.violet.framework.plugin.IDiagramPlugin` files from all six plugin JARs are merged by `maven-shade-plugin` inside `violetproduct-swing` so `ServiceLoader.load(IDiagramPlugin.class)` returns them all at runtime.

---

## 3. violet-framework — Subsystem Map

```mermaid
graph TD
  subgraph FW[violet-framework]
    direction LR

    subgraph Core["Core"]
      DI["injection.bean<br/><b>ManiocFramework</b><br/>@ManagedBean · @InjectedBean<br/>@ImplementedBy · @PostConstruct<br/>BeanFactory · BeanInjector"]
      DIb["injection.resources<br/><b>ResourceBundleInjector</b><br/>@ResourceBundleBean"]
    end

    subgraph Model["Graph Model"]
      Abs["product.diagram.abstracts<br/><b>IGraph / AbstractGraph / GraphRegistry</b>"]
      Nod["abstracts.node<br/><b>AbstractNode / RectangularNode<br/>EllipticalNode / INode<br/>IResizableNode / ICroppableNode</b>"]
      Edg["abstracts.edge<br/><b>AbstractEdge / SegmentedLineEdge<br/>ShapeEdge / ColorableEdge<br/>ITransitionPoint</b>"]
      Prop["abstracts.property<br/><b>MultiLineString / ArrowHead<br/>BentStyle / LineStyle<br/>AngleStyle / ChoiceList</b>"]
      Com["product.diagram.common<br/><b>NoteNode / NoteEdge / PointNode<br/>ImageNode / DiagramLink</b>"]
    end

    subgraph UI["Workspace Shell"]
      Wsp["workspace.Workspace<br/>(composes SideBar + EditorPart)"]
      EP["workspace.editorpart<br/><b>EditorPart · BehaviorManager</b>"]
      SB["workspace.sidebar<br/><b>SideBar</b>"]
      Beh["editorpart.behavior<br/><b>×34 behaviors</b>"]
    end

    subgraph IO["I/O & Persistence"]
      F["framework.file<br/>IFile · LocalFile · GraphFile"]
      Persist["file.persistence<br/><b>XHTML / XML / JSON / StandardJava</b><br/>+ Violet016BackportFormatService"]
      Cho["file.chooser<br/>IFileChooserService"]
      Exp["file.export<br/>FileExportService"]
      Name["file.naming<br/>FileNamingService · ExtensionFilter"]
    end

    subgraph Plug["Plugins"]
      Plg["framework.plugin<br/><b>PluginLoader · PluginRegistry<br/>IDiagramPlugin · AbstractPlugin</b>"]
      Ext["plugin.extensionpoint<br/>Violet016FileFilterExtensionPoint"]
    end

    subgraph Aux["Auxiliary"]
      Theme["theme<br/><b>ITheme × 6</b> + ThemeManager"]
      Dlg["dialog · DialogFactory"]
      Pref["userpreferences<br/>UserPreferencesService"]
      PropEd["propertyeditor<br/>CustomPropertyEditor + 10 custom editors"]
      SX["swingextension × 8"]
      Print["printer · PrintEngine"]
      Util["util · NanoHTTPD, VersionChecker,<br/>PDFGraphics2DStringWriter, ..."]
    end
  end

  Wsp --> EP
  Wsp --> SB
  EP --> Beh
  EP --> Abs
  Beh -. fires on mouse/keyboard .-> EP
  Plg --> Plg
  Persist --> Abs
  F --> Persist
  Cho --> F
  Exp --> F
  Name --> Plg
  Theme -. look-and-feel .-> SX
  Com --> Nod
  Com --> Edg
  Prop -.annotations.-> Nod
  Prop -.annotations.-> Edg
  PropEd -.renders.-> Prop
  DI -.injects.-> Wsp
  DI -.injects.-> Plg
  DI -.injects.-> Theme
  Util --> Persist
  Pref -.launch prefs.-> DI
  Dlg -.dialogs.-> EP
```

---

## 4. Graph Model — Class Hierarchy

```mermaid
classDiagram
  class IGraph~interface~ {
    <<interface>>
    +addNode(INode)
    +addEdge(IEdge)
    +getNodes() List~INode~
    +getEdges() List~IEdge~
    +getAllNodes() List~INode~
    +getAllEdges() List~IEdge~
    +draw(Graphics2D)
    +getBounds() Rectangle2D
  }

  class AbstractGraph {
    <<abstract>>
    -nodes : List~INode~
    -edges : List~IEdge~
    +addNode(INode)
    +addEdge(IEdge)
    +removeNode(INode)
    +removeEdge(IEdge)
    +connect(IEdge, INode, INode)
    +layout(Graphics2D)
  }

  class GraphRegistry {
    <<utility>>
    +register(IGraph)
    +getGraph(IGraph) GraphType
  }

  class INode~interface~ {
    <<interface>>
    +getLocation() Point2D
    +setLocation(Point2D)
    +getBounds() Rectangle2D
    +contains(Point2D)
    +translate(int, int)
    +draw(Graphics2D)
    +getShape() Shape
    +getConnectionPoints() List~Point2D~
  }

  class AbstractNode {
    <<abstract>>
    #id : Id
    -location : Point2D
    -backgroundColor : Color
    -borderColor : Color
    -textColor : Color
    +getId() Id
    +getProperty~T~()
  }

  class RectangularNode {
    <<abstract>>
    +getBounds() Rectangle2D
    +getShape() Rectangle2D
  }

  class EllipticalNode {
    <<abstract>>
    +getBounds() Rectangle2D
    +getShape() Ellipse2D
  }

  class IResizableNode~interface~ {
    <<interface>>
    +getResizeDirection() ResizeDirection
    +resize(ResizeDirection)
  }

  class ICroppableNode~interface~ {
    <<interface>>
    +getCropInsets() CropInsets
    +setCropInsets(CropInsets)
  }

  class IEdge~interface~ {
    <<interface>>
    +getStart() INode
    +getEnd() INode
    +setStart(INode)
    +setEnd(INode)
    +draw(Graphics2D)
    +getConnectionPoints() List~Point2D~
  }

  class AbstractEdge {
    <<abstract>>
    -start : INode
    -end : INode
    +getStart() INode
    +getEnd() INode
    +getPoints() List~Point2D~
  }

  class SegmentedLineEdge {
    <<abstract>>
    #transitionPoints : List~ITransitionPoint~
    +addTransitionPoint(ITransitionPoint)
    +setBentStyle(BentStyle)
  }

  class ShapeEdge {
    <<abstract>>
    +getShape() Shape
  }

  class ColorableEdge {
    <<abstract>>
    -color : Color
    +getColor() Color
  }

  class ITransitionPoint~interface~ {
    <<interface>>
    +getLocation() Point2D
    +setLocation(Point2D)
  }

  IGraph <|.. AbstractGraph
  AbstractGraph <|-- ClassDiagramGraph
  AbstractGraph <|-- SequenceDiagramGraph
  AbstractGraph <|-- ActivityDiagramGraph
  AbstractGraph <|-- StateDiagramGraph
  AbstractGraph <|-- ObjectDiagramGraph
  AbstractGraph <|-- UseCaseDiagramGraph
  AbstractGraph ..> GraphRegistry : registered in

  INode <|.. AbstractNode
  AbstractNode <|-- RectangularNode
  AbstractNode <|-- EllipticalNode
  INode <|.. IResizableNode
  IResizableNode <|.. RectangularNode
  INode <|.. ICroppableNode
  ICroppableNode <|.. ImageNode

  IEdge <|.. AbstractEdge
  AbstractEdge <|-- SegmentedLineEdge
  AbstractEdge <|-- ShapeEdge
  SegmentedLineEdge <|-- ColorableEdge
  SegmentedLineEdge --> ITransitionPoint : uses
```

### Reusable "common" nodes (used by every plugin)

```mermaid
classDiagram
  class NoteNode {
    «abstracts.common»
    +NoteNode(String)
    +draw(Graphics2D)
  }
  class NoteEdge
  class PointNode
  class ImageNode {
    +setImage(Icon)
    +getImage() Icon
  }
  class DiagramLink {
    +DiagramLink(IFile)
    +getFile() IFile
  }
  class DiagramLinkNode {
    +DiagramLinkNode(IFile)
  }

  AbstractNode <|-- NoteNode
  AbstractNode <|-- PointNode
  AbstractNode <|-- ImageNode
  AbstractNode <|-- DiagramLinkNode
  AbstractEdge <|-- NoteEdge
  DiagramLinkNode --> DiagramLink : wraps
```

### Editable property types (annotated on nodes / edges)

```mermaid
classDiagram
  class MultiLineString {
    -text : String
    +MultiLineString(String)
    +getText() String
    +setText(String)
    +equals(Object) boolean
    +clone() Object
  }
  class ArrowHead {
    <<enumeration>>
    NONE
    TRIANGLE
    V
    BLACK_TRIANGLE
    DIAMOND
    BLACK_DIAMOND
  }
  class BentStyle {
    <<enumeration>>
    STRAIGHT
    HV
    VH
    HVH
    VHV
  }
  class LineStyle {
    <<enumeration>>
    SOLID
    DOTTED
    DASHED
  }
  class AngleStyle {
    <<enumeration>>
    NONE
    FORK
    TURN_DOWN
    TURN_UP
  }
  class ChoiceList {
    -choices : String
    +ChoiceList(String)
    +getChoices() List~String~
  }
  MultiLineString ..> JLabel : renders HTML
```

---

## 5. Manioc — Custom DI Framework

The project deliberately ships **its own** lightweight IoC container (not Spring) in a single ~350-line file: `framework.injection.bean.ManiocFramework`.

```mermaid
classDiagram
  class ManiocFramework {
    <<single file, multi-class>>
  }
  namespace ManiocFramework {
    class BeanFactory {
      <<singleton>>
      +register(Class, Object)
      +getBean(Class) Object
      +getFactory() BeanFactory
    }
    class BeanInjector {
      <<singleton>>
      +inject(Object)
      +getInjector() BeanInjector
    }
    class ManiocException {
      +ManiocException(String)
    }
    class DefaultApplicationContext {
      +load(String) ApplicationContext
    }
    class ApplicationContext~interface~ {
      <<interface>>
      +getBean(Class) Object
    }
  }

  class ManagedBean~annotation~ {
    <<@ManagedBean>>
    singleton : boolean
  }
  class InjectedBean~annotation~ {
    <<@InjectedBean>>
    mandatory : boolean
  }
  class ImplementedBy~annotation~ {
    <<@ImplementedBy>>
    value : Class
  }
  class PostConstruct~annotation~ {
    <<@PostConstruct>>
  }
  class PreDestroy~annotation~ {
    <<@PreDestroy>>
  }
  class ResourceBundleBean~annotation~ {
    <<@ResourceBundleBean>>
    bundleName : String
  }
  class ResourceBundleInjector {
    +inject(Object)
  }

  BeanInjector ..> ManagedBean : scans for
  BeanInjector ..> InjectedBean : resolves
  BeanInjector ..> ImplementedBy : resolves interface
  BeanInjector ..> PostConstruct : invokes
  BeanInjector ..> PreDestroy : invokes
  ResourceBundleInjector ..> ResourceBundleBean : scans for
  ResourceBundleInjector --> BeanFactory : delegates bean lookup
```

### DI lifecycle

```mermaid
sequenceDiagram
  autonumber
  participant App as @ManagedBean Service
  participant BI as BeanInjector (singleton)
  participant BF as BeanFactory (singleton)
  participant RBI as ResourceBundleInjector
  participant Anno as Annotations

  Note over App: `new MyService()`<br/>then `BeanInjector.getInjector().inject(this)`

  BI->>Anno: scan class for @InjectedBean fields
  BI->>BF: getBean(fieldType)
  alt bean is an interface
    BI->>Anno: read @ImplementedBy
    BI->>BF: register impl instance if not already
  end
  BF-->>BI: resolved bean
  BI->>App: assign field via reflection
  BI->>Anno: scan for @PostConstruct methods
  BI->>App: invoke postConstruct()
  BI->>RBI: inject(this) for i18n bundles
  RBI->>BF: lookup @ResourceBundleBean bundle name
  RBI->>App: assign bundle
```

### Where `@InjectedBean` is used

```mermaid
graph LR
  subgraph Beans["@ManagedBean singletons"]
    TM[ThemeManager]
    PR[PluginRegistry]
    MF[MainFrame]
    UMS[UserPreferencesService]
    LP[LaunchingPreferences]
    FS[IFilePersistenceService<br/>XHTMLPersistenceService]
    DAOI[IUserPreferencesDao]
    FCS[IFileChooserService]
    CJS[CheerpJInterfaceService]
  end

  subgraph App["UMLEditorApplication (composition root)"]
    UA[UMLEditorApplication]
  end

  subgraph Injected["@InjectedBean fields on UA"]
    VC[VersionChecker]
    PL[PluginLoader]
    UPS[UserPreferencesService]
    LPf[LaunchingPreferences]
    UPD[IUserPreferencesDao]
    MFf[MainFrame]
    FPS[IFilePersistenceService]
  end

  UA -.registers.-> LP
  UA -.registers.-> FS
  UA -.registers.-> DAO
  UA -.registers.-> FCS
  UA -.registers.-> CJS
  UA -.injects self.-> VC
  UA -.injects self.-> PL
  UA -.injects self.-> UPS
  UA -.injects self.-> LPf
  UA -.injects self.-> UPD
  UA -.injects self.-> MFf
  UA -.injects self.-> FPS
```

---

## 6. Plugin System (Java SPI)

```mermaid
graph LR
  subgraph Each["Each violetplugin-* JAR"]
    subgraph MetaInf["META-INF/services/"]
      SP["com.horstmann.violet.framework.plugin.IDiagramPlugin"]
    end
    PluginClass["ClassDiagramPlugin<br/>(etc.)"]
    SP -. one-line text entry .-> PluginClass
  end

  subgraph FW["violet-framework"]
    Loader["PluginLoader<br/>@ManagedBean"]
    Registry["PluginRegistry<br/>@ManagedBean"]
    IDP["IDiagramPlugin"]
    AP["AbstractPlugin<br/>(base impl)"]
  end

  subgraph Product["violetproduct-swing"]
    Shade["maven-shade-plugin<br/>(merges SPI entries)"]
    Boot["UMLEditorApplication"]
  end

  PluginClass -. implements .-> IDP
  PluginClass -. extends .-> AP

  Shade -. merges .-> SP
  Boot -> Loader: "pluginLoader.installPlugins()"
  Loader -> "ServiceLoader.load(IDiagramPlugin.class)" : SPI discovery
  "ServiceLoader.load(IDiagramPlugin.class)" --> PluginClass : instances
  Loader -> Registry : "register(plugin)"
  Registry -. getDiagramPlugins() .-> Boot
```

### `IDiagramPlugin` contract

```mermaid
classDiagram
  class IDiagramPlugin~interface~ {
    <<interface>>
    +getGraph() IGraph
    +getNodePrototypes() List~INode~
    +getEdgePrototypes() List~IEdge~
    +getFileExtension() String
    +getName() String
    +getCategory() String
    +getResourceBundleBaseName() String
  }
  class AbstractPlugin {
    <<abstract>>
    #serial : long
    +getSerial() long
  }
  class Violet016FileFilterExtensionPoint~interface~ {
    <<interface>>
    +getFileFilters() Map
  }

  IDiagramPlugin <|.. AbstractPlugin
  AbstractPlugin <|-- ClassDiagramPlugin
  AbstractPlugin <|-- SequenceDiagramPlugin
  AbstractPlugin <|-- ActivityDiagramPlugin
  AbstractPlugin <|-- StateDiagramPlugin
  AbstractPlugin <|-- ObjectDiagramPlugin
  AbstractPlugin <|-- UseCaseDiagramPlugin
  Violet016FileFilterExtensionPoint <|.. ClassDiagramPlugin
  Violet016FileFilterExtensionPoint <|.. SequenceDiagramPlugin
  Violet016FileFilterExtensionPoint <|.. StateDiagramPlugin
  Violet016FileFilterExtensionPoint <|.. ObjectDiagramPlugin
  Violet016FileFilterExtensionPoint <|.. UseCaseDiagramPlugin
```

---

## 7. Behavior System — Chain of Responsibility

`EditorPartBehaviorManager` fires every registered `IEditorPartBehavior` on every mouse / keyboard event. Each behavior decides whether it cares; if so, it consumes the event.

```mermaid
classDiagram
  class IEditorPartBehavior~interface~ {
    <<interface>>
    +onMousePressed(MouseEvent)
    +onMouseReleased(MouseEvent)
    +onMouseDragged(MouseEvent)
    +onMouseMoved(MouseEvent)
    +onMouseClicked(MouseEvent)
    +onKeyPressed(KeyEvent)
    +onKeyReleased(KeyEvent)
    +onKeyTyped(KeyEvent)
  }
  class AbstractEditorPartBehavior {
    <<abstract>>
    +enableFor(INode)
    +disableFor(INode)
  }
  class BehaviorUtils {
    <<utility>>
    +toScreenPoint(...)
    +toDiagramPoint(...)
  }

  IEditorPartBehavior <|.. AbstractEditorPartBehavior

  AbstractEditorPartBehavior <|-- AddNodeBehavior
  AbstractEditorPartBehavior <|-- AddEdgeBehavior
  AbstractEditorPartBehavior <|-- AddTransitionPointBehavior
  AbstractEditorPartBehavior <|-- DragSelectedBehavior
  AbstractEditorPartBehavior <|-- DragGraphBehavior
  AbstractEditorPartBehavior <|-- DragTransitionPointBehavior
  AbstractEditorPartBehavior <|-- ResizeNodeBehavior
  AbstractEditorPartBehavior <|-- CropNodeBehavior
  AbstractEditorPartBehavior <|-- SelectByClickBehavior
  AbstractEditorPartBehavior <|-- SelectByLassoBehavior
  AbstractEditorPartBehavior <|-- SelectByDistanceBehavior
  AbstractEditorPartBehavior <|-- SelectAllBehavior
  AbstractEditorPartBehavior <|-- EditSelectedBehavior
  AbstractEditorPartBehavior <|-- ColorizeBehavior
  AbstractEditorPartBehavior <|-- ChangeThicknessBehavior
  AbstractEditorPartBehavior <|-- ChangeToolByWeelBehavior
  AbstractEditorPartBehavior <|-- ZoomByWheelBehavior
  AbstractEditorPartBehavior <|-- CutCopyPasteBehavior
  AbstractEditorPartBehavior <|-- ShowMenuOnRightClickBehavior
  AbstractEditorPartBehavior <|-- ResetGraphToolBarOnRightClickBehavior
  AbstractEditorPartBehavior <|-- FileCouldBeSavedBehavior
  AbstractEditorPartBehavior <|-- AutoSaveBehavior
  AbstractEditorPartBehavior <|-- SwingRepaintingBehavior
  AbstractEditorPartBehavior <|-- UndoRedoCompoundBehavior

  UndoRedoCompoundBehavior o-- UndoRedoOnAddBehavior
  UndoRedoCompoundBehavior o-- UndoRedoOnDragBehavior
  UndoRedoCompoundBehavior o-- UndoRedoOnResizeBehavior
  UndoRedoCompoundBehavior o-- UndoRedoOnColorizeBehavior
  UndoRedoCompoundBehavior o-- UndoRedoOnCropBehavior
  UndoRedoCompoundBehavior o-- UndoRedoOnEditBehavior
  UndoRedoCompoundBehavior o-- UndoRedoOnRemoveBehavior
  UndoRedoCompoundBehavior o-- UndoRedoOnTransitionPointChangeBehavior

  AbstractEditorPartBehavior ..> BehaviorUtils : uses
```

### Behavior firing chain

```mermaid
flowchart LR
  EV([Swing mouse /<br/>keyboard event])
  EP[EditorPart]
  BM[EditorPartBehaviorManager]

  EV --> EP
  EP --> BM
  BM --> B1[AddNode]
  BM --> B2[AddEdge]
  BM --> B3[DragSelected]
  BM --> B4[DragGraph]
  BM --> B5[SelectByClick]
  BM --> B6[SelectByLasso]
  BM --> B7[ResizeNode]
  BM --> B8[CropNode]
  BM --> B9[EditSelected]
  BM --> B10[Colorize]
  BM --> B11[UndoRedoCompound]
  BM --> B12[ShowMenuOnRightClick]
  BM --> B13[ZoomByWheel]
  BM --> B14[AutoSave / FileCouldBeSaved]

  B11 -.undo/redo.-> H[Undo history stack]
  B14 -.every 10s.-> SV[Save dirty graphs]
```

---

## 8. Workspace Shell — UI Composition

```mermaid
graph TD
  MainFrame["MainFrame (JFrame)<br/>@ManagedBean · top-level window"]
  Splash["SplashScreen<br/>(overlays on boot)"]
  Welcome["WelcomePanel<br/>(empty state)"]

  subgraph Workspace["Workspace (per open file)"]
    WP["WorkspacePanel<br/>(JPanel · BorderLayout)"]
    SB["SideBar (WEST)"]
    EP["EditorPart (CENTER)"]
  end

  subgraph SBbody["SideBar internals"]
    ColorBar[colortools<br/>ColorToolsBarPanel]
    GraphBar[graphtools<br/>GraphToolsBarPanel<br/>+ GraphToolsBarButton]
    EditorBar[editortools<br/>EditorToolsPanel]
    ThicknessBar[thicknesstools<br/>ThicknessToolsBarPanel]
    OptionalBar[optionaltools<br/>OptionalToolsPanel]
    Scroll[ScrollPaneNavigatorPanel]
  end

  subgraph EPbody["EditorPart internals"]
    UI[EditorPartUI]
    Sel[EditorPartSelectionHandler]
    BMan[EditorPartBehaviorManager<br/>×34 behaviors]
    Grid[IGrid / PlainGrid / EmptyGrid]
  end

  MainFrame --> Splash
  MainFrame --> Welcome
  MainFrame --> WP
  WP --> SB
  WP --> EP
  SB --> ColorBar
  SB --> GraphBar
  SB --> EditorBar
  SB --> ThicknessBar
  SB --> OptionalBar
  SB --> Scroll

  EP --> UI
  EP --> Sel
  EP --> BMan
  EP --> Grid

  GraphBar -.click to insert.-> EP
  ColorBar -.colorize.-> EP
  EditorBar -.zoom / save.-> EP
  ThicknessBar -.line width.-> EP
  OptionalBar -.plugin extras.-> EP
```

---

## 9. Persistence Stack

```mermaid
classDiagram
  class IFilePersistenceService~interface~ {
    <<interface>>
    +write(IGraphFile)
    +read(IGraphFile) IGraph
    +getFileExtension() String
  }
  class XHTMLPersistenceService {
    +write(IGraphFile)
    +read(IGraphFile)
    -wrapInHtml(String) String
    -embedPngPreview(IGraph) String
  }
  class XMLPersistenceService {
    +write(IGraphFile)
    +read(IGraphFile)
  }
  class JSONPersistenceService {
    +write(IGraphFile)
    +read(IGraphFile)
  }
  class StandardJavaFilePersistenceService {
    +write(IGraphFile)
    +read(IGraphFile)
  }
  class Violet016BackportFormatService {
    +getOldClassNames() Map
    +getNewClassNames() Map
  }

  IFilePersistenceService <|.. XHTMLPersistenceService
  IFilePersistenceService <|.. XMLPersistenceService
  IFilePersistenceService <|.. JSONPersistenceService
  IFilePersistenceService <|.. StandardJavaFilePersistenceService

  XHTMLPersistenceService ..> Violet016BackportFormatService : delegates legacy mapping
  XMLPersistenceService ..> Violet016BackportFormatService : delegates legacy mapping
```

### File I/O supporting types

```mermaid
classDiagram
  class IFile~interface~ {
    <<interface>>
    +getDirectory() String
    +getFilename() String
    +getAbsolutePath() String
    +exists() boolean
    +delete() boolean
  }
  class LocalFile {
    -file : File
    +LocalFile(File)
    +getDirectory() String
  }
  class IGraphFile~interface~ {
    <<interface>>
    +getGraphFile() IFile
    +getDiagramFile() IFile
  }
  class GraphFile {
    -graphFile : IFile
    -diagramFile : IFile
    +GraphFile(IFile)
  }
  class IFileReader~interface~ {
    <<interface>>
    +read(String) byte[]
  }
  class IFileWriter~interface~ {
    <<interface>>
    +write(String, byte[])
  }
  class IFileDeleter~interface~ {
    <<interface>>
    +delete(String)
  }
  class JFileReader
  class JFileWriter
  class JFileDeleter
  class CheerpJFileReader
  class CheerpJStorageFileWriter
  class CheerpJStorageFileDeleter

  IFile <|.. LocalFile
  IGraphFile <|.. GraphFile
  GraphFile --> LocalFile : wraps

  IFileReader <|.. JFileReader
  IFileReader <|.. CheerpJFileReader
  IFileWriter <|.. JFileWriter
  IFileWriter <|.. CheerpJStorageFileWriter
  IFileDeleter <|.. JFileDeleter
  IFileDeleter <|.. CheerpJStorageFileDeleter
```

### Persistence flow (save → open)

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant M as FileMenu
  participant FCS as IFileChooserService
  participant FPS as XHTMLPersistenceService
  participant BP as Violet016BackportFormatService
  participant FW as IFileWriter
  participant F as LocalFile

  rect rgb(238, 248, 238)
  Note over U,F: Save
  U->>M: Save As...
  M->>FCS: chooseFile()
  FCS-->>M: target file
  M->>FPS: write(IGraphFile)
  FPS->>BP: remap legacy classes
  FPS->>FW: write(path, htmlBytes)
  FW->>F: write bytes
  end

  rect rgb(238, 248, 248)
  Note over U,F: Open
  U->>M: Open...
  M->>FCS: chooseFile()
  FCS-->>M: source file
  M->>FPS: read(IGraphFile)
  FPS->>BP: remap legacy classes
  FPS->>FW: read(path) → bytes
  FW-->>FPS: html content
  FPS-->>M: IGraph (typed by plugin)
  end
```

---

## 10. Themes

```mermaid
classDiagram
  class ITheme~interface~ {
    <<interface>>
    +getName() String
    +install()
    +getThemeInfo() ThemeInfo
  }
  class AbstractTheme {
    <<abstract>>
    -name : String
    -themeInfo : ThemeInfo
  }
  class BasicTheme
  class ClassicMetalTheme
  class BlueAmbianceTheme
  class DarkAmbianceTheme
  class DarkBlueTheme
  class FlatLightTheme

  ITheme <|.. AbstractTheme
  AbstractTheme <|-- BasicTheme
  AbstractTheme <|-- ClassicMetalTheme
  AbstractTheme <|-- BlueAmbianceTheme
  AbstractTheme <|-- DarkAmbianceTheme
  AbstractTheme <|-- DarkBlueTheme
  AbstractTheme <|-- FlatLightTheme

  class ThemeManager {
    +getInstalledThemes() List~ITheme~
    +setTheme(String)
    +getCurrentTheme() ITheme
  }
  class ThemeInfo {
    +getTitle() String
    +getLogoPath() String
    +getAuthor() String
  }
  ThemeManager --> ITheme : manages
  AbstractTheme --> ThemeInfo
```

---

## 11. Diagram Plugins

### 11.1 Plugin ↔ Node ↔ Edge matrix

```mermaid
graph TD
  subgraph CD["violetplugin-classdiagram<br/>ClassDiagramGraph<br/>.class.violet.html"]
    CD_N1[ClassNode]
    CD_N2[InterfaceNode]
    CD_N3[PackageNode]
    CD_E1[AssociationEdge]
    CD_E2[AggregationEdge]
    CD_E3[CompositionEdge]
    CD_E4[DependencyEdge]
    CD_E5[InheritanceEdge]
    CD_E6[InterfaceInheritanceEdge]
    CD_N1 & CD_N2 & CD_N3 --> CD_Graph[(ClassDiagramGraph)]
    CD_E1 & CD_E2 & CD_E3 & CD_E4 & CD_E5 & CD_E6 --> CD_Graph
  end

  subgraph SD["violetplugin-sequencediagram<br/>SequenceDiagramGraph<br/>.seq.violet.html"]
    SD_N1[LifelineNode]
    SD_N2[ActivationBarNode]
    SD_E1[CallEdge]
    SD_E2[ReturnEdge]
    SD_N1 & SD_N2 --> SD_Graph[(SequenceDiagramGraph)]
    SD_E1 & SD_E2 --> SD_Graph
  end

  subgraph AD["violetplugin-activitydiagram<br/>ActivityDiagramGraph<br/>.activity.violet.html"]
    AD_N1[ActivityNode]
    AD_N2[DecisionNode]
    AD_N3[SynchronizationBarNode]
    AD_N4[SignalSendingNode]
    AD_N5[SignalReceiptNode]
    AD_N6[ScenarioStartNode]
    AD_N7[ScenarioEndNode]
    AD_E1[ActivityTransitionEdge]
    AD_N1 & AD_N2 & AD_N3 & AD_N4 & AD_N5 & AD_N6 & AD_N7 --> AD_Graph[(ActivityDiagramGraph)]
    AD_E1 --> AD_Graph
  end

  subgraph ST["violetplugin-statediagram<br/>StateDiagramGraph<br/>.state.violet.html"]
    ST_N1[StateNode]
    ST_N2[CircularInitialStateNode]
    ST_N3[CircularFinalStateNode]
    ST_E1[StateTransitionEdge]
    ST_N1 & ST_N2 & ST_N3 --> ST_Graph[(StateDiagramGraph)]
    ST_E1 --> ST_Graph
  end

  subgraph OD["violetplugin-objectdiagram<br/>ObjectDiagramGraph<br/>.object.violet.html"]
    OD_N1[ObjectNode]
    OD_N2[FieldNode]
    OD_E1[ObjectRelationshipEdge]
    OD_E2[ObjectReferenceEdge]
    OD_N1 & OD_N2 --> OD_Graph[(ObjectDiagramGraph)]
    OD_E1 & OD_E2 --> OD_Graph
  end

  subgraph UC["violetplugin-usecasediagram<br/>UseCaseDiagramGraph<br/>.ucase.violet.html"]
    UC_N1[ActorNode]
    UC_N2[UseCaseNode]
    UC_E1[UseCaseRelationshipEdge]
    UC_N1 & UC_N2 --> UC_Graph[(UseCaseDiagramGraph)]
    UC_E1 --> UC_Graph
  end

  CD_Graph -. extends .-> AbsGraph[AbstractGraph]
  SD_Graph -. extends .-> AbsGraph
  AD_Graph -. extends .-> AbsGraph
  ST_Graph -. extends .-> AbsGraph
  OD_Graph -. extends .-> AbsGraph
  UC_Graph -. extends .-> AbsGraph
```

### 11.2 Per-plugin class shape

```mermaid
classDiagram
  direction LR
  class ClassDiagramGraph {
    +getNodePrototypes() List~INode~
    +getEdgePrototypes() List~IEdge~
    +getFileExtension() String
  }
  class ClassDiagramPlugin {
    +getName() String
    +getFileExtension() String
    +getFileFilters() Map
  }
  class ClassNode {
    -name : MultiLineString
    -attributes : MultiLineString
    -methods : MultiLineString
  }
  class InterfaceNode
  class PackageNode
  class ClassRelationshipEdge {
    <<abstract>>
    #arrowHead : ArrowHead
    #lineStyle : LineStyle
    #bentStyle : BentStyle
  }
  class AssociationEdge
  class AggregationEdge
  class CompositionEdge
  class DependencyEdge
  class InheritanceEdge
  class InterfaceInheritanceEdge

  AbstractGraph <|-- ClassDiagramGraph
  AbstractPlugin <|-- ClassDiagramPlugin
  RectangularNode <|-- ClassNode
  RectangularNode <|-- InterfaceNode
  RectangularNode <|-- PackageNode
  SegmentedLineEdge <|-- ClassRelationshipEdge
  ClassRelationshipEdge <|-- AssociationEdge
  ClassRelationshipEdge <|-- AggregationEdge
  ClassRelationshipEdge <|-- CompositionEdge
  ClassRelationshipEdge <|-- DependencyEdge
  ClassRelationshipEdge <|-- InheritanceEdge
  ClassRelationshipEdge <|-- InterfaceInheritanceEdge

  ClassDiagramPlugin ..> ClassDiagramGraph : getGraph()
  ClassDiagramPlugin ..> ClassNode : prototypes
  ClassDiagramPlugin ..> InterfaceNode : prototypes
  ClassDiagramPlugin ..> PackageNode : prototypes
  ClassDiagramPlugin ..> AssociationEdge : prototypes
  ClassDiagramPlugin ..> AggregationEdge : prototypes
  ClassDiagramPlugin ..> CompositionEdge : prototypes
  ClassDiagramPlugin ..> DependencyEdge : prototypes
  ClassDiagramPlugin ..> InheritanceEdge : prototypes
  ClassDiagramPlugin ..> InterfaceInheritanceEdge : prototypes
```

### 11.3 The other five plugins

```mermaid
classDiagram
  direction LR
  class SequenceDiagramGraph
  class LifelineNode
  class ActivationBarNode
  class CallEdge
  class ReturnEdge

  AbstractGraph <|-- SequenceDiagramGraph
  AbstractNode <|-- LifelineNode
  RectangularNode <|-- ActivationBarNode
  SegmentedLineEdge <|-- CallEdge
  SegmentedLineEdge <|-- ReturnEdge
```

```mermaid
classDiagram
  direction LR
  class ActivityDiagramGraph
  class ActivityNode
  class DecisionNode
  class SynchronizationBarNode
  class SignalSendingNode
  class SignalReceiptNode
  class ScenarioStartNode
  class ScenarioEndNode
  class ActivityTransitionEdge

  AbstractGraph <|-- ActivityDiagramGraph
  RectangularNode <|-- ActivityNode
  AbstractNode <|-- DecisionNode
  RectangularNode <|-- SynchronizationBarNode
  AbstractNode <|-- SignalSendingNode
  AbstractNode <|-- SignalReceiptNode
  AbstractNode <|-- ScenarioStartNode
  AbstractNode <|-- ScenarioEndNode
  SegmentedLineEdge <|-- ActivityTransitionEdge
```

```mermaid
classDiagram
  direction LR
  class StateDiagramGraph
  class StateNode
  class CircularInitialStateNode
  class CircularFinalStateNode
  class StateTransitionEdge

  AbstractGraph <|-- StateDiagramGraph
  RectangularNode <|-- StateNode
  EllipticalNode <|-- CircularInitialStateNode
  EllipticalNode <|-- CircularFinalStateNode
  SegmentedLineEdge <|-- StateTransitionEdge
```

```mermaid
classDiagram
  direction LR
  class ObjectDiagramGraph
  class ObjectNode
  class FieldNode
  class ObjectRelationshipEdge
  class ObjectReferenceEdge

  AbstractGraph <|-- ObjectDiagramGraph
  RectangularNode <|-- ObjectNode
  RectangularNode <|-- FieldNode
  SegmentedLineEdge <|-- ObjectRelationshipEdge
  SegmentedLineEdge <|-- ObjectReferenceEdge
```

```mermaid
classDiagram
  direction LR
  class UseCaseDiagramGraph
  class ActorNode
  class UseCaseNode
  class UseCaseRelationshipEdge

  AbstractGraph <|-- UseCaseDiagramGraph
  AbstractNode <|-- ActorNode
  EllipticalNode <|-- UseCaseNode
  SegmentedLineEdge <|-- UseCaseRelationshipEdge
```

---

## 12. violetproduct-swing — Application Composition

```mermaid
graph TD
  UA["UMLEditorApplication<br/>(main entry point)"]
  AS["ApplicationStopper<br/>(shutdown hook)"]

  subgraph CheerpJ["cheerpj/ — CheerpJ (Java→JS) bridge"]
    CJI[CheerpJInterfaceService]
    CJFC[CheerpJFileChooserService]
    CJFM[CheerpJFileMenu]
    CJFMC[CheerpJFileMenuCustomizerCommand]
    CJFR[CheerpJFileReader]
    CJFSW[CheerpJStorageFileWriter]
    CJFSD[CheerpJStorageFileDeleter]
    CJDFW[CheerpJDownloadFileWriter]
  end

  subgraph GUI["gui/"]
    MF["MainFrame<br/>@ManagedBean JFrame"]
    SP[SplashScreen]
    WP[WelcomePanel]
    WPO[WelcomePanelOld]
  end

  subgraph Menu["menu/"]
    MF2[MenuFactory]
    FileM[FileMenu]
    EditM[EditMenu]
    ViewM[ViewMenu]
    DocM[DocumentMenu]
    HelpM[HelpMenu]
    MU[MenuUtils]
  end

  subgraph Help["help/"]
    HM[HelpManager]
    SD[ShortcutDialog]
    AD[AboutDialog]
  end

  subgraph SwingExt["swingextension/"]
    TBB[TextBubbleBorder]
    VASP[VerticalAutoScrollPane]
    WBUI[WelcomeButtonUI]
  end

  UA --> AS
  UA --> MF
  UA --> FileM
  UA --> SP
  UA --> WP
  UA --> CJFC
  UA --> CJI
  UA --> CJFR
  UA --> CJFSW
  UA --> CJFSD
  UA --> CJDFW

  MF --> MF2
  MF2 --> FileM & EditM & ViewM & DocM & HelpM
  FileM --> CJFM
  CJFM --> CJFMC
  HelpM --> HM
  HM --> SD
  HM --> AD

  WP -.uses.-> SwingExt
```

### Menu wiring

```mermaid
graph LR
  MF[MainFrame]
  MF2[MenuFactory @ManagedBean]
  FileM[FileMenu]
  EditM[EditMenu]
  ViewM[ViewMenu]
  DocM[DocumentMenu]
  HelpM[HelpMenu]

  MF --> MF2
  MF2 -. builds JMenuBar .-> FileM & EditM & ViewM & DocM & HelpM

  FileM -. New / Open / Save / Export / Print .-> DocM
  EditM -. Undo / Redo / Cut / Copy / Paste / Select All .-> WS[Workspace]
  ViewM -. Zoom / Theme / Toolbar .-> MainFrame
  HelpM -. Help / Shortcuts / About .-> HM[HelpManager]
```

---

## 13. CheerpJ Bridge — Web Build

```mermaid
graph LR
  subgraph Browser["Web Browser"]
    JS["JavaScript host<br/>(CheerpJ runtime)"]
    DOM["DOM file input<br/>/ localStorage / IndexedDB"]
  end

  subgraph Java["Violet (compiled to JS)"]
    UA[UMLEditorApplication]
    CJI[CheerpJInterfaceService<br/>@ManagedBean]
    CJFC[CheerpJFileChooserService]
    CJFM[CheerpJFileMenu]
    CJFR[CheerpJFileReader]
    CJFSW[CheerpJStorageFileWriter]
    CJDFW[CheerpJDownloadFileWriter]
    CJFSD[CheerpJStorageFileDeleter]
  end

  JS <--> CJI : "native bridge<br/>(window.* JSBI)"
  CJI -. triggers .-> CJFM
  CJFC -. implements .-> IFCS[(IFileChooserService)]
  CJFR -. implements .-> IFR[(IFileReader)]
  CJFSW -. implements .-> IFW[(IFileWriter)]
  CJDFW -. implements .-> IFW
  CJFSD -. implements .-> IFD[(IFileDeleter)]

  CJFR <--> DOM : "read bytes"
  CJFSW <--> DOM : "write bytes"
  CJFSD <--> DOM : "delete bytes"
  CJDFW <--> DOM : "download anchor"

  UA --> CJI
  UA -. chooses at boot.-> CJFC : "-cheerpjMode"
```

> In CheerpJ mode, `LaunchingPreferences.isCheerpjMode()` returns `true`, and `UMLEditorApplication` registers `CheerpJFileChooserService` (instead of `JFileChooserService`) plus all CheerpJ storage implementations.

---

## 14. Application Startup Sequence

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant JVM as JVM
  participant UA as UMLEditorApplication.main
  participant BF as BeanFactory
  participant BI as BeanInjector
  participant PL as PluginLoader
  participant SL as ServiceLoader
  participant PR as PluginRegistry
  participant VC as VersionChecker
  participant UPS as UserPreferencesService
  participant MF as MainFrame
  participant WS as Workspace
  participant EP as EditorPart

  U->>JVM: java -jar violetumleditor.jar [file]
  JVM->>UA: main(args)
  UA->>BF: register(LaunchingPreferences, ...)
  UA->>BF: register(IFilePersistenceService, XHTMLPersistenceService)
  UA->>BF: register(IUserPreferencesDao, DefaultUserPreferencesDao)
  alt -cheerpjMode
    UA->>BF: register(IFileChooserService, CheerpJFileChooserService)
  else
    UA->>BF: register(IFileChooserService, JFileChooserService)
  end
  UA->>BF: register(CheerpJInterfaceService, ...)
  UA->>BI: inject(this)
  BI-->>UA: injected @InjectedBean fields

  UA->>UA: createDefaultWorkspace()
  UA->>PL: installPlugins()
  PL->>SL: load(IDiagramPlugin.class)
  SL-->>PL: 6 plugin instances
  PL->>PR: register each
  UA->>VC: checkJavaVersion()
  UA->>MF: setMaximized()
  UA->>MF: SplashScreen.displayOverEditor(...)
  UA->>UPS: getOpenedFilesDuringLastSession()
  UPS-->>UA: List<IFile>
  loop each file
    UA->>WS: new Workspace(GraphFile)
    UA->>MF: addWorkspace(ws)
  end
  UA->>MF: setActiveWorkspace(activeFile)
  UA->>MF: setVisible(true)

  Note over WS,EP: User starts editing →<br/>behaviors fire on every mouse/key event
```

---

## 15. Diagram Editor — State Machine

```mermaid
stateDiagram-v2
  [*] --> Idle : Workspace created

  Idle --> SelectingNode : click on node
  Idle --> SelectingEmpty : click on canvas
  Idle --> Lassoing : drag on canvas
  Idle --> AddingNode : GraphTool "Class" clicked → click on canvas
  Idle --> AddingEdge : GraphTool "Association" clicked → drag from node
  Idle --> Panning : middle/space-drag
  Idle --> Zooming : Ctrl+wheel
  Idle --> ContextMenu : right-click

  SelectingNode --> Dragging : drag with selection
  SelectingNode --> Resizing : drag a resize handle
  SelectingNode --> Editing : F2 / double-click
  SelectingNode --> Colorizing : pick from color bar
  SelectingNode --> Cutting : Ctrl+X
  SelectingNode --> Deleting : Del
  SelectingNode --> Idle : Esc / click empty

  SelectingEmpty --> Lassoing : drag
  SelectingEmpty --> Idle : release
  Lassoing --> Idle : release

  AddingNode --> Idle : node dropped
  AddingEdge --> Idle : drop on target node
  AddingEdge --> AddingEdge : through intermediate point

  Dragging --> Idle : release
  Resizing --> Idle : release
  Editing --> Idle : commit / cancel
  Colorizing --> Idle : color picked
  Cutting --> Idle : clipboard written
  Deleting --> Idle : node removed (UndoRedoCompound)

  Panning --> Idle : release
  Zooming --> Idle : wheel up
  ContextMenu --> Idle : menu closed
```

---

## 16. Property Editor & Custom Editors

```mermaid
classDiagram
  class CustomPropertyEditor~interface~ {
    <<interface>>
    +getEditor() Component
    +getValue() Object
    +setValue(Object)
  }
  class CustomPropertyEditorSupport {
    -value : Object
    +getValue() Object
    +setValue(Object)
  }
  class CustomPropertyEditorLayout {
    -title : String
    +getTitle() String
  }
  class ICustomPropertyEditor~interface~ {
    <<interface>>
  }
  class MultiLineStringEditor {
    +getValue() Object
  }
  class ColorEditor
  class ArrowHeadEditor
  class BentStyleEditor
  class AngleStyleEditor
  class LineStyleEditor
  class ChoiceListEditor
  class ImageEditor
  class ImageIconEditor
  class StringEditor
  class AbstractDiagramLinkEditor

  CustomPropertyEditor <|.. CustomPropertyEditorSupport
  CustomPropertyEditorSupport --> CustomPropertyEditorLayout
  CustomPropertyEditorSupport <|-- MultiLineStringEditor
  CustomPropertyEditorSupport <|-- ColorEditor
  CustomPropertyEditorSupport <|-- ArrowHeadEditor
  CustomPropertyEditorSupport <|-- BentStyleEditor
  CustomPropertyEditorSupport <|-- AngleStyleEditor
  CustomPropertyEditorSupport <|-- LineStyleEditor
  CustomPropertyEditorSupport <|-- ChoiceListEditor
  CustomPropertyEditorSupport <|-- ImageEditor
  CustomPropertyEditorSupport <|-- ImageIconEditor
  CustomPropertyEditorSupport <|-- StringEditor
  CustomPropertyEditorSupport <|-- AbstractDiagramLinkEditor

  MultiLineStringEditor ..> MultiLineString : edits
  ColorEditor ..> Color : edits
  ArrowHeadEditor ..> ArrowHead : edits
  BentStyleEditor ..> BentStyle : edits
  LineStyleEditor ..> LineStyle : edits
  AngleStyleEditor ..> AngleStyle : edits
  ChoiceListEditor ..> ChoiceList : edits
```

---

## 17. User Preferences & i18n

```mermaid
graph TD
  subgraph Prefs["userpreferences"]
    IUPD[IUserPreferencesDao]
    DUPD[DefaultUserPreferencesDao]
    AUPD[AppletUserPreferencesDao]
    JNLP[JNLPUserPreferencesDao<br/>(eclipseplugin only · stale)]
    UPS[UserPreferencesService]
    LP[LaunchingPreferences<br/>(CLI parsing)]
    PSF[PreferencesServiceFactory]
    PC[PreferencesConstant]
    PF[PreferredFile]
  end

  LP -. reads .-> PC
  LP -. -reset / -english / -kioskMode / -autoSave / -cheerpjMode .-> UA[UMLEditorApplication]
  IUPD <|.. DUPD
  IUPD <|.. AUPD
  IUPD <|.. JNLP
  UPS --> IUPD : dao
  UPS --> PC
  PSF --> UPS
  UPS --> PF

  subgraph I18N["injection.resources"]
    RBI[ResourceBundleInjector]
    RSP[ResourceShortcutProvider]
    RF[ResourceFactory]
    RBU[ResourceBundleUtils]
    RBC[ResourceBundleConstant]
  end

  RBI ..> ResourceBundleBean : @ResourceBundleBean
  RF --> RBC
  RF --> RSP
```

### Resource bundle files (co-located with Java sources)

| Source dir | Files |
|---|---|
| `violet-framework/src/main/java/**` | `*_de.properties`, `*_fr.properties`, `*_pl.properties` |
| `violetproduct-swing/src/main/java/**` | same convention |
| `violet-framework/src/main/resources/properties/` | `FileStrings`, `NodeAndEdgeStrings`, `OtherStrings`, `SyntaxDiagramStrings` (+ `_de`, `_fr`) |
| `violetplugin-*/src/main/resources/properties/` | `<Name>DiagramGraphStrings{,_de,_fr}.properties` |

---

## 18. Packaging Pipeline

```mermaid
flowchart LR
  subgraph Build["Maven Reactor Build"]
    m1[mvn install violet-framework]
    m2[mvn install violetplugin-* ×6]
    m3[mvn package violetproduct-swing]
    m4[mvn package violetproduct-exe]
    m5[mvn package violetproduct-deb]
  end

  m1 --> FW[(violet-framework.jar)]
  m2 --> Pjars[(6 plugin jars)]
  FW --> m3
  Pjars --> m3
  m3 --> Uber["violetumleditor-2.3.2-SNAPSHOT.jar<br/>(fat JAR, shaded, SPI merged)"]

  Uber --> m4
  m4 -. launch4j .-> Exe["violetumleditor.exe<br/>(Windows)"]
  m4 -. jsign + keytool .-> Exe
  Exe -. maven-antrun (SCP) .-> SF[SourceForge]

  Uber --> m5
  m5 -. jdeb .-> Deb["violetumleditor_2.3.2.deb"]
```

### `violetproduct-exe` (Windows) detail

```mermaid
graph LR
  Swing[violetproduct-swing uber-JAR]
  Copy[maven-dependency-plugin<br/>copy-dependencies]
  L4J[launch4j-maven-plugin<br/>.exe wrapper]
  KT[keytool-maven-plugin<br/>generate self-signed cert]
  JSign[jsign-maven-plugin<br/>sign .exe]
  AntRun[maven-antrun-plugin<br/>scp to SourceForge]

  Swing --> Copy --> L4J --> KT --> JSign --> AntRun
```

### `violetproduct-deb` (Debian) detail

```mermaid
graph LR
  Swing[violetproduct-swing uber-JAR]
  Copy[maven-dependency-plugin]
  JDeb[jdeb 1.10]

  Swing --> Copy
  Copy --> JDeb
  JDeb --> Bundle[/usr/share/violetumleditor/]
  JDeb --> Desktop[/usr/share/applications/<br/>violetumleditor.desktop]
  JDeb --> Icon[/usr/share/icons/hicolor/72x72/apps/<br/>violetumleditor.png]
  JDeb --> Script[/usr/share/violetumleditor/<br/>violetumleditor.sh]
```

---

## 19. Orphan / Disabled Modules

These directories exist on disk but are **not** listed in the parent POM's `<modules>` element. They are stale, disabled, or experimental.

### 19.1 `violetproduct-eclipseplugin` — Eclipse RCP host

```mermaid
graph TD
  VP[VioletPlugin<br/>Eclipse activator]
  Edit[VioletUMLEditor<br/>org.eclipse.ui.editors]
  DC[DiagramComposite<br/>SWT/Swing composite]
  EP[EclipseTheme]
  ED[EclipseDialogFactory]
  EC[EclipseColorPicker]
  FDT[FileDropTargetListener]

  subgraph File["file/"]
    EFC[EclipseFileChooserService]
    EFO[EclipseFileOpener]
    EFS[EclipseFileSaver]
  end

  subgraph Tools["tools/"]
    DP[DiagramPrinter]
    EU[EclipseUtils]
    JFM[JavaFileModel]
  end

  subgraph Wizards["wizards/ (6 × new file)"]
    NW[NewWizard abstract]
    NA[NewActivityDiagramWizard]
    NC[NewClassDiagramWizard]
    NO[NewObjectDiagramWizard]
    NS[NewSequenceDiagramWizard]
    NSt[NewStateDiagramWizard]
    NU[NewUseCaseDiagramWizard]
  end

  Actions[actions/PrintAction]

  VP --> Edit
  Edit --> DC
  DC --> Workspace[violet-workspace from Swing]
  Edit --> EP
  Edit --> ED
  Edit --> EC
  Edit --> FDT
  Edit --> EFC
  Edit --> EFO
  Edit --> EFS
  DC --> DP
  VP --> Actions
  VP --> NW
  NW --> NA & NC & NO & NS & NSt & NU
```

> ⚠️ **Inconsistency**: the eclipseplugin's `dedicatedApplicationContext-eclipse.xml` is a **Spring** XML file referencing `com.horstmann.violet.framework.display.dialog.DialogFactory` — a class that **does not exist** in the current framework. The module is stale and is not built by the parent reactor.

### 19.2 `violetproduct-jnlp` — Java Web Start

```mermaid
graph LR
  Swing[violetproduct-swing uber-JAR]
  JNLP[webstart-maven-plugin]
  KS[keystore.jks]
  T[template.vm]

  Swing --> JNLP
  KS --> JNLP
  T --> JNLP
  JNLP --> Art[violetumleditor.jnlp]
```

### 19.3 `violetproduct-rpm` — RPM (commented-out)

```mermaid
graph LR
  Swing[violetproduct-swing uber-JAR]
  IF[maven-install-plugin<br/><b>commented out</b>]
  Art[violet.desktop · violet.png · violet.sh]

  Swing -.-> IF -.-> RPM[violetumleditor.rpm]
  Art -. input .-> IF
```

---

## 20. Cross-Module Knowledge Map

```mermaid
mindmap
  root((Violet UML Editor))
    Framework
      DI Manioc
      Plugin SPI
      Persistence XHTML XML JSON
      Behavior Chain x34
      Theme x6
    Graph Model
      IGraph AbstractGraph
      INode Rectangular Elliptical
      IEdge SegmentedLine Shape
      MultiLineString ArrowHead BentStyle
    Plugins
      Class
        ClassNode InterfaceNode PackageNode
        6 edges
      Sequence
        LifelineNode ActivationBarNode
        CallEdge ReturnEdge
      Activity
        Activity Decision Sync Signal
        Scenario start end
      State
        State Initial Final
      Object
        ObjectNode FieldNode
        Relationship Reference
      UseCase
        ActorNode UseCaseNode
    Products
      Swing
        MainFrame WelcomePanel
        MenuFactory x5
        CheerpJ bridge x8
      Exe
        launch4j + jsign
      Deb
        jdeb
      Eclipse orphan
      JNLP orphan
      RPM orphan
    Utilities
      NanoHTTPD CheerpJ
      PDFGraphics2DStringWriter
      VersionChecker
      PrintEngine
```

---

## 21. End-to-End Summary — Data Flow

```mermaid
flowchart LR
  subgraph User[User Input]
    Mouse((Mouse events))
    Keyboard((Keyboard))
    File(File open / save)
  end

  subgraph UI[UI Layer]
    Frame[MainFrame]
    Bar[SideBar<br/>color · graph · editor · thickness · optional]
    Editor[EditorPart]
    Behaviors[×34 behaviors]
    Menu[FileMenu · EditMenu · ViewMenu · DocumentMenu · HelpMenu]
  end

  subgraph Model[Model Layer]
    WS[Workspace]
    Graph[IGraph / AbstractGraph]
    Nodes[INode / AbstractNode]
    Edges[IEdge / AbstractEdge]
  end

  subgraph Core[Core Services]
    DI[Manioc DI]
    Plugin[PluginLoader + Registry]
    Pref[UserPreferencesService]
    Persist[XHTMLPersistenceService]
    CheerpJ[CheerpJInterfaceService]
  end

  subgraph Storage[Storage]
    Disk[(Local file system<br/>or CheerpJ DOM storage)]
  end

  User --> Frame --> Menu --> Editor
  Mouse --> Behaviors --> Editor --> Graph
  Keyboard --> Behaviors
  Bar -.insert prototype.-> Graph
  Graph --> Nodes
  Graph --> Edges

  Frame -.injects.-> DI
  DI -.wired with.-> Plugin
  Plugin -. discovered from .-> Core
  Plugin -. getDiagramPlugins .-> Bar

  File --> Menu --> Persist
  Persist <--> Disk
  CheerpJ <--> Disk
  Pref -. restores last session .-> Frame
```

---

## 22. Quick Reference — Numbers

| Item | Count |
|---|---|
| Active modules in parent POM | 10 |
| Orphan / disabled modules | 3 (eclipseplugin, jnlp, rpm) |
| Diagram plugins | 6 (class, sequence, activity, state, object, usecase) |
| Behavior classes (in `editorpart.behavior`) | 34 + `BehaviorUtils` |
| Themes | 6 (Basic, ClassicMetal, BlueAmbiance, DarkAmbiance, DarkBlue, FlatLight) |
| Persistence services | 4 (XHTML, XML, JSON, StandardJava) + 1 backport |
| Custom property editors | 10 |
| Swing extensions | 8 |
| File extensions per plugin | `.class.violet.html`, `.seq.violet.html`, `.activity.violet.html`, `.state.violet.html`, `.object.violet.html`, `.ucase.violet.html` |
| Java version target | 17 |
| Application version | `2.3.2-SNAPSHOT` |
| Maven group | `com.horstmann.violet` |
| License | GPLv2+ |
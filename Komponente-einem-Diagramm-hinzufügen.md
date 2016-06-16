# Komponente einem Diagramm hinzufügen
Als Beipiel wird ein Erweiterter Kommentar einem FlowView Diagramm hinzugefügt.

## Schritt 1: Model erstellen
Die Klasse _ExtendedCommentComponent_ wird im Projekt _FlowDesign.Model_ im Ordner Components/FlowView erstellt.
Da es sich um eine Komponente handelt, welche später einem FlowView Diagramm hinzugefügt werden soll, muss die neue Komponente von _FlowViewComponent_ erben.

    // Beispiel 1 - Neues Component Model
    public class ExtendedCommentComponent : FlowViewComponent
    {
        public string Header { get; set; }
        public string Text { get; set; }

        public ExtendedCommentComponent()
        {
            // Type ist in FlowViewComponent als Enum definiert
            FlowViewType = FlowViewTypes.ExtendedComment;
        }
    }

Damit im _ExtendedCommentComponent_ der richtige Typ der Komponente hinzugefügt werden kann, muss in der Datei Components/FlowView/FlowViewComponent.cs der Enum _FlowViewTypes_ um _ExtendedComment_ erweitert werden.

    // Beispiel 1 - FlowView Enum in FlowViewComponent
    public enum FlowViewTypes
    {
        Undefined,
        Modul,
        InputOutput,
        // Enum um neuen Typ fuer die neu erstellte Komponente erweitert
        ExtendedComment,
    }

Damit die Komponente auch gespeichert werden kann, muss in Components/FlowView/FlowViewComponent.cs eine Annotation hinzugefügt werden.

    [XmlInclude(typeof(ModulComponent))]
    [XmlInclude(typeof(InputOutputComponent))]
    // Include fuer den Erweiterten Kommentar
    [XmlInclude(typeof(ExtendedCommentComponent))]
    public class FlowViewComponent : Component
    { 
        public FlowViewTypes FlowViewType { get; set; } = FlowViewTypes.Undefined;

        public FlowViewComponent()
        {
            Type = ComponentType.FlowView;
        }
    }

## Schritt 2: Anpassung des Component Service
Diese Erweiterung ist im Projekt _FlowDesign.Service_ vorzunehmen.
Als erstes muss in der Klasse ComponentServices/FlowViewComponentService.cs ein Key hinzugefügt werden.

    // Beispiel 2 - Key in FlowViewComponentService hinzufuegen
    private const string MODUL_COMPONENT_KEY = "Modul";
    private const string INPUT_OUTPUT_COMPONENT_KEY = "Input/Output";
    // Neu hinzugefuegter Key
    private const string EXTENDED_COMMENT_COMPONENT_KEY = "Erweiterter Kommentar";

Der Key ist der Wert, welcher später in der Auswahlliste der verfügbaren Komponenten im UI angezeigt wird. Er wird als Variable festgelegt, damit bei einer Änderung des Keys nicht an unterschiedlichen Stellen im Code der Wert geändert werden muss. 

Damit der Key auch in die Liste der verfügbaren Komponenten auf der UI angezeigt werden kann, muss er einer Liste hinzugefügt werden.
Die Methode befindet sich in der gleichen Datei. Die Methode selbst stammt aus dem Interface _IComponentService_, das alle ComponentServices implementiert.

    // Beispiel 2 - Key der Liste "result" hinzufuegen
    public List<string> GetAvailableComponents()
    {
        List<string> result = new List<string>();
    
        result.Add(MODUL_COMPONENT_KEY);
        result.Add(INPUT_OUTPUT_COMPONENT_KEY);
        result.Add(CommonComponentKeys.TEXT_COMPONENT_KEY);
        result.Add(CommonComponentKeys.COMMENT_COMPONENT_KEY);
        // Hinzugefuegter Key
        result.Add(EXTENDED_COMMENT_COMPONENT_KEY);
    
        return result;
    }

Um dem Diagramm schlussendlich die Komponente hinzuzufügen, wird die Methode _AddComponent(...)_ erweitert.

    // Beispiel 2 - Methode um Komponente erweitertern
    public Component AddComponent(string componentKey, Diagram diagram, PositionInfo positionInfo)
    {
        Component component = null;
    
        if (componentKey == MODUL_COMPONENT_KEY)
        {
            component = new ModulComponent {Name = "Modul" };
            component.UIProperties.Width = 200;
        }
    
        if(componentKey == INPUT_OUTPUT_COMPONENT_KEY)
        {
            component = new InputOutputComponent { Name = "Input/Output" };
        }
    
        // Neue Komponente
        if(componentKey == EXTENDED_COMMENT_COMPONENT_KEY)
        {
            component = new ExtendedCommentComponent
            {
                // Defaultwerte ueber den Objektinitialisierer festlegen
                Name = "ExtendedComment",
                Header = "Erweiterter Kommentar",
                Text = "Dies ist ein erweiterter Kommentar",
            };
        }
    
        if (component != null)
        {
            component.ParentDiagramID = diagram.ID;
            component.UIProperties.Left = positionInfo.LeftPosition - component.UIProperties.Width * 0.5;
            component.UIProperties.Top = positionInfo.TopPosition - component.UIProperties.Height * 0.5;
    
            // Fuegt dem Diagramm die Komponente hinzu
            diagram.DiagramComponents.Add(component);
        }
    
        return component;
    }

Hier muss noch der Übergabeparameter _componentType_ erklärt werden. Die UI kennt bei der Erstellung der Komponenten nur die Werte aus den am Anfang der Klasse festgelegten Keys. Soll nun von der UI aus eine neue Komponente erzeugt werden, übergibt sie der Methode _AddComponent(string componentKey, ....)_ aus _IComponentService_ diesen Key. Der ComponentService weiß über diesen Key, welche Komponente erstellt werden soll.

## Schritt 3: Erstellung des ViewModels
Diese Änderung ist im Projekt _FlowDesign.UI_ vorzunehmen. Zuerst wird dem Ordner ViewModels/ComponentViewModels/FlowViewViewModels ein ViewModel mit dem Namen _ExtendedCommentComponentViewModel_ hinzugefügt. Die neue Klasse muss von _ComponentViewModel_ erben, das die Basisklasse für alle ComponentViewModels ist. Es muss darauf geachtet werden, dass der Namespace _FlowDesign.UI.ViewModels.ComponentViewModels_ lautet, da die UI diesen Namespace kennt. Es wäre möglich einen Namespace einzuführen, der _FlowDesign.UI.ViewModels.ComponentViewModels.FlowViewViewModels_ heißt und dann nur die ViewModels eines FlowView Diagramms kennt, aber dann muss dieser Namespace in der XMAL in der er verwendet wird definiert werden. Der Einfachheit halber wird hier darauf verzichtet. Hinweis: Visual Studio kann automatisch einen Konstruktor generieren, der zur Basisklasse passt, allerdings wird dann dem _ExtendedCommentComponentViewModel_ Konstruktor als ersten Parameter _Component_ als Typ übergeben und nicht _ExtendedCommentComponent_. Der Parameter sollte zum richten Typ geändert werden, damit später nicht ausversehen eine falsche Komponente übergeben wird.

    // Beispiel 3 - Neues ViewModel erstellen
    namespace FlowDesign.UI.ViewModels.ComponentViewModels
    {
        public class ExtendedCommentComponentViewModel : ComponentViewModel
        {
            
            public ExtendedCommentComponentViewModel(ExtendedCommentComponent component, MainPageViewModel parentViewModel) : base(component, parentViewModel)
            {
            }
        }
    }

Damit die Eigenschaften des erweiterten Kommentars (Header und Text) auch richtig mit der UI verbunden werden können, wird dem _ExtendedCommentComponentViewModel_ noch zwei C# Properties hinzugefügt, die als Wrapper für die Properties von _ExtendedCommentComponent_ dienen. Dadurch ist es möglich das _PropertyChangedEvent_ von ViewModels zu nutzen. Dieses Event informiert die UI, dass sich der Wert einer Property geändert hat und aktualisiert das UI-Element, das mit der Property verbunden ist. Die Wrapper Properties sollten nur erstellt werden, wenn sie auch von der UI aus geändert werden sollen.

    // Beispiel 3 - Anlegen von Wrapper Properties
    public string Header
    {
        get
        {
            return ((ExtendedCommentComponent)Component).Header;
        }
    
        set
        {
            ((ExtendedCommentComponent)Component).Header = value;
            RaisePropertyChanged();
        }
    }
    
    public string Text
    {
        get
        {
            return ((ExtendedCommentComponent)Component).Text;
        }
   
        set
        {
            ((ExtendedCommentComponent)Component).Text = value;
            RaisePropertyChanged();
        }
    }

Damit die Werte des Erweiterten Kommentars auch im Eigenschaften Panel der UI auftauchen, muss dem _ExtendedCommentComponentViewModel_ zwei _SinglePropertyDescription_ hinzufügt werden. Diese erstellen auf der UI ein Label und ein Textfeld. Die Liste _PropertyDescriptions_ ist bestandteil von _ComponentViewModel_. Der erste Parameter einer _SinglePropertyDescription_ ist der Name der C# Property. Dieser wird genutzt um das DataBinding zu dieser Property herzustellen. Der zweite Parameter ist der Name der auf der UI als Label angezeigt wird.

    // Beispiel 3 - Hinzufuegen von Eigenschaften
    public ExtendedCommentComponentViewModel(ExtendedCommentComponent component, MainPageViewModel parentViewModel) : base(component, parentViewModel)
    {
        PropertyDescriptions.Add(new SinglePropertyDescription("Header", "Ueberschrift"));
        PropertyDescriptions.Add(new SinglePropertyDescription("Text", "Text"));
    }

Um das ViewModel zu erstellen, wird die Methode _CreateViewModelsFromComponent(...)_ der Klasse ViewModelFactories/FlowViewViewModelFactory.cs erweitert. Hier kommt der Typ zum Einsatz der in _FlowViewTypes_ definiert wurde. Es wird eine Liste von ViewModels zurückgegeben, da die Möglichkeit besteht, dass ein UI-Element mehrere ViewModels hat. Zum Beispiel besteht eine Linie aus drei ViewModels. Die Linie an sich, und zwei ViewModels für die Anfasser mit denen die Linie verschoben werden kann.

    // Beispiel 3 - Erstellung des ExtendedCommentComponentViewModel
    public List<ComponentViewModel> CreateViewModelsFromComponent(Component component, Diagram parentDiagram, MainPageViewModel parentViewModel)
    {
        FlowViewComponent flowViewComponent = (FlowViewComponent)component;

        if(flowViewComponent.FlowViewType == FlowViewTypes.Modul)
        {
            return new List<ComponentViewModel> { new ModulComponentViewModel((ModulComponent)component, parentViewModel) };
        }

        if(flowViewComponent.FlowViewType == FlowViewTypes.InputOutput)
        {
            return new List<ComponentViewModel> { new InputOutputComponentViewModel((InputOutputComponent)component, parentViewModel) };
        }

        // ViewModel Erstellung fuer den Erweiterten Kommentar
        if(flowViewComponent.FlowViewType == FlowViewTypes.ExtendedComment)
        {
            return new List<ComponentViewModel> { new ExtendedCommentComponentViewModel((ExtendedCommentComponent)component, parentViewModel) };
        }

        // Eine leere Liste zurueck geben, falls fuer eine Komponente kein ViewModel existiert.
        return new List<ComponentViewModel>();
    }

## Schritt 4: Festlegung der Darstellung
Änderungen sind in Pages/MainDiagramPage.xaml vorzunehmen. Im ItemsControl _x:Name="diagramCanvas"_ muss ein DataTemplate innerhalb des Tags _<ItemsControl.Resources>...</ItemsControl.Resources>_ erstellt werden, dass festlegt wie das ViewModel auf der UI dagestellt wird.

    // Beispiel 4 - Darstellung
    <DataTemplate DataType="{x:Type componentViewModels:ExtendedCommentComponentViewModel}">
        <componentControls:ComponentContainerControl DataContext="{Binding}">
            <Border Background="CornflowerBlue"
                    BorderBrush="Green"
                    BorderThickness="2"
                    IsHitTestVisible="False">
                        <StackPanel>
                            <TextBlock FontWeight="Bold" Text="{Binding Header}" />
                            <TextBlock Text="{Binding Text}" />
                        </StackPanel>
            </Border>
        </componentControls:ComponentContainerControl>
    </DataTemplate>

Der _componentControls:ComponentContainerControl_ sorgt dafür, dass das UI-Element vergrößert/verkleinert und verschoben werden kann.
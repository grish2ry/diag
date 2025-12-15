classDiagram
    %% Интерфейсы
    interface ICellLifeStrategy {
        +GetNext(context: CellContext) CellType
    }

    interface ICellStrategyProvider {
        +GetStrategy(type: CellType) ICellLifeStrategy
    }

    interface ICellFactory {
        +Create(x: int, y: int, type: CellType) Cell
    }

    %% Перечисления и записи
    class CellType {
        <<enumeration>>
        White
        Black
        Empty
    }

    class CellContext {
        <<record>>
        +Self: CellType
        +WhiteN: int
        +BlackN: int
        +AliveN: int
    }

    class Validate {
        <<static>>
        +Coords(x: int, y: int, width: int, height: int) bool
    }

    %% Основные классы
    class Cell {
        +X: int
        +Y: int
        +IdleN: int
        +Type: CellType
        -strategyProvider: ICellStrategyProvider
        +Cell(x: int, y: int, type: CellType, strategyProvider: ICellStrategyProvider)
        +SetPosition(newX: int, newY: int) void
        +PlanNext(context: CellContext) void
    }

    class CellStrategyProvider {
        -_strategies: Dictionary~CellType, ICellLifeStrategy~
        +CellStrategyProvider(strategies: Dictionary~CellType, ICellLifeStrategy~)
        +GetStrategy(type: CellType) ICellLifeStrategy
    }

    class ClassicEmptyStrategy {
        +GetNext(context: CellContext) CellType
    }

    class ClassicWhiteStrategy {
        +GetNext(context: CellContext) CellType
    }

    class ColonyWhiteStrategy {
        +GetNext(context: CellContext) CellType
    }

    class ColonyBlackStrategy {
        +GetNext(context: CellContext) CellType
    }

    class Colony {
        +colony: List~Cell~
        +Dx: int
        +Dy: int
        -random: Random
        +Colony()
    }

    class Scanner {
        -terrain: Terrain
        +colonies: List~Colony~
        +Scanner(terrain: Terrain)
        +FindColonies() void
        -obligColon(cell: Cell, colony: Colony, visited: bool[,]) void
    }

    class Terrain {
        -width: int
        -height: int
        -cells: Cell[,]
        -scanner: Scanner
        -random: Random
        -cellFactory: ICellFactory
        +Cells: Cell[,]
        +Width: int
        +Height: int
        +Terrain(width: int, height: int, cellFactory: ICellFactory)
        +GetNeighbors(cell: Cell) IEnumerable~Cell~
        +MoveColonies() void
        +Update() void
        +Reinitialize(newFactory: ICellFactory) void
        +SetCell(x: int, y: int, type: CellType, factory: ICellFactory) void
        -InitializeRandom() void
        -BuildContext(cell: Cell) CellContext
    }

    %% Отношения наследования
    ICellStrategyProvider <|.. CellStrategyProvider : implements
    ICellLifeStrategy <|.. ClassicEmptyStrategy : implements
    ICellLifeStrategy <|.. ClassicWhiteStrategy : implements
    ICellLifeStrategy <|.. ColonyWhiteStrategy : implements
    ICellLifeStrategy <|.. ColonyBlackStrategy : implements

    %% Ассоциации и зависимости
    Cell --> ICellStrategyProvider : uses
    CellStrategyProvider --> ICellLifeStrategy : contains
    CellStrategyProvider --> CellType : uses
    
    Terrain --> Scanner : contains
    Terrain --> Cell : contains
    Terrain --> ICellFactory : uses
    Terrain --> Validate : uses
    
    Scanner --> Terrain : references
    Scanner --> Colony : creates
    Scanner --> Cell : processes
    
    Colony --> Cell : contains
    
    CellContext --> CellType : uses
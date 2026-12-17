# Layout Virtualization in WPF Kanban

Layout virtualization improves scrolling and drag-and-drop speed on boards with many cards. When enabled, only the cards that intersect a column's visible area, plus a buffer of one viewport height above and below, are measured and arranged. Other cards keep their place in the column but are not laid out until they scroll near the viewport.

## Overview

**Purpose:** Reduce layout work on large columns
**Member:** `EnableVirtualization` (bool, default `false`)
**Events and methods:** None
**Limit:** Not applied when swim lanes are configured

## When to Use

- Columns hold hundreds or thousands of cards
- Cards use complex templates
- Scrolling or dragging feels slow

Skip it for boards with few cards. It gives no benefit there.

## Step 1: Enable Virtualization

```xml
<kanban:SfKanban x:Name="kanban"
                 EnableVirtualization="True"
                 ItemsSource="{Binding Cards}"
                 ColumnMappingPath="Category"
                 AutoGenerateColumns="False">
    <kanban:KanbanColumn Title="Open" Categories="Open"/>
    <kanban:KanbanColumn Title="In Progress" Categories="In Progress"/>
    <kanban:KanbanColumn Title="Done" Categories="Done"/>
    <kanban:SfKanban.DataContext>
        <local:ViewModel/>
    </kanban:SfKanban.DataContext>
</kanban:SfKanban>
```

```csharp
this.kanban.ItemsSource = new ViewModel().Cards;
this.kanban.EnableVirtualization = true;

// Disable layout virtualization.
this.kanban.EnableVirtualization = false;
```

You can change the property at runtime. Columns switch between the virtualized and regular layout automatically.

### ViewModel with 5000 Cards

```csharp
public class ViewModel
{
    public ViewModel()
    {
        this.Cards = new ObservableCollection<KanbanModel>();

        for (int i = 1; i <= 5000; i++)
        {
            this.Cards.Add(new KanbanModel()
            {
                Title = "Task - " + i,
                Description = "Description of task " + i + ".",
                Category = i % 3 == 0 ? "Done" : (i % 2 == 0 ? "In Progress" : "Open")
            });
        }
    }

    public ObservableCollection<KanbanModel> Cards { get; set; }
}
```

## How It Works

| Aspect | Behavior |
|--------|----------|
| Layout (UI) virtualization | Cards near the viewport are measured and arranged. The rest are not. |
| Card order and scroll extent | Unchanged. Unlaid cards stay in the column and visual tree, so the scroll bar, order and indexes match the non-virtualized board. |
| Drag and drop | The dragged card and its drop placeholder are always laid out. |
| Data virtualization | Not supported. All `ItemsSource` items are still created and kept in memory. |

Virtualization lowers layout cost. It does not create or release cards on demand.

## Supported Scenarios

These behave the same as without virtualization:

- Card drag and drop between columns and within a column
- Single and multiple card selection
- [Searching](searching.md) and [filtering](filtering.md)
- [Sorting](sorting.md)
- Adding, removing and updating items in `ItemsSource`
- Custom card templates

## Unsupported Scenarios

Virtualization is not applied, and cards are laid out as usual, when:

- [Swim lanes](swimlanes.md) are configured, even if `EnableVirtualization` is `true`
- `EnableVirtualization` is `false` (the default)

## Performance Guidelines

- Memory use stays the same, because every card is still created. For very large data sets, load or filter data in the view model, or use [filtering](filtering.md) and [searching](searching.md) to show fewer cards.
- Complex card templates gain the most.
- Heights of cards not yet laid out are estimated. With varying card heights, the scroll bar thumb size can change slightly while scrolling.

## Gotchas

- Setting `EnableVirtualization="True"` on a board with `SwimlaneKey` has no effect. Remove swim lanes if you need virtualization.
- Virtualization does not reduce memory. Do not use it as a fix for memory problems.

## Related

- [getting-started.md](getting-started.md)
- [searching.md](searching.md)
- [filtering.md](filtering.md)
- [swimlanes.md](swimlanes.md)

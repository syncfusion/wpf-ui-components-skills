# Filtering Cards in WPF Kanban

Filtering shows only the cards whose field values meet the conditions you set, for example cards assigned to one person or cards with a given tag. It applies to all columns and swim lanes. The `ItemsSource` collection is never modified.

## Overview

**Purpose:** Show cards that match exact or partial field values
**Members:** `Filters`, `KanbanFilterCriteria`, `KanbanFilterMatch`, `ClearFilters()`
**Default:** `Filters` is empty, so all cards are shown
**Events:** None. Handle `Filters.CollectionChanged` to observe changes.

## When to Use

- Users pick an assignee, tag or other field value to narrow the board
- You need AND/OR combinations across fields
- You want filtering together with [searching](searching.md)

## Members

| Member | Type | Purpose |
|--------|------|---------|
| `Filters` | `ObservableCollection<KanbanFilterCriteria>` | Active conditions. Read-only property: add to it, do not assign it. |
| `KanbanFilterCriteria.Field` | string | Card field name. Default `string.Empty`. |
| `KanbanFilterCriteria.Value` | object | Value to compare. Default `null`. |
| `KanbanFilterCriteria.Match` | `KanbanFilterMatch` | Comparison mode. Default `Equals`. |
| `KanbanFilterMatch.Equals` | enum value | Field value equals `Value`. Case-sensitive. |
| `KanbanFilterMatch.Contains` | enum value | Field value contains `Value`. Not case-sensitive. For collection fields such as `Tags`, any entry containing `Value` matches. |
| `ClearFilters()` | method | Removes all conditions and shows all cards. |

## Step 1: Add a Filter

`Field` must match a property on your data model. The cards refresh each time the collection changes.

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="*"/>
    </Grid.RowDefinitions>
    <Grid.DataContext>
        <local:ViewModel/>
    </Grid.DataContext>
    <StackPanel Orientation="Horizontal" Margin="10">
        <Button Content="Nancy's cards" Click="OnFilterByAssignee"/>
        <Button Content="Clear filters" Click="OnClearFilters" Margin="10,0,0,0"/>
    </StackPanel>
    <kanban:SfKanban x:Name="kanban"
                     Grid.Row="1"
                     ItemsSource="{Binding Cards}"
                     ColumnMappingPath="Category"
                     AutoGenerateColumns="False">
        <kanban:KanbanColumn Title="Open" Categories="Open"/>
        <kanban:KanbanColumn Title="In Progress" Categories="In Progress"/>
        <kanban:KanbanColumn Title="Done" Categories="Done"/>
    </kanban:SfKanban>
</Grid>
```

```csharp
private void OnFilterByAssignee(object sender, RoutedEventArgs e)
{
    this.kanban.Filters.Add(new KanbanFilterCriteria
    {
        Field = "Assignee",
        Value = "Nancy",
        Match = KanbanFilterMatch.Equals
    });
}

private void OnClearFilters(object sender, RoutedEventArgs e)
{
    this.kanban.ClearFilters();
}
```

### ViewModel

```csharp
public class ViewModel
{
    public ViewModel()
    {
        this.Cards = new ObservableCollection<KanbanModel>()
        {
            new KanbanModel() { Title = "Login page crash", Description = "Fix the crash on the login page.", Category = "Open", Assignee = "Nancy", Tags = new string[] { "Bug", "UI" } },
            new KanbanModel() { Title = "Payment API", Description = "Integrate the payment gateway API.", Category = "In Progress", Assignee = "Andrew", Tags = new string[] { "Feature", "API" } },
            new KanbanModel() { Title = "Report export", Description = "Export the report to PDF format.", Category = "In Progress", Assignee = "Nancy", Tags = new string[] { "Feature" } },
            new KanbanModel() { Title = "Slow dashboard", Description = "Analyze the dashboard loading bug.", Category = "Open", Assignee = "Janet", Tags = new string[] { "Bug", "Performance" } },
            new KanbanModel() { Title = "Release notes", Description = "Prepare the notes for the release.", Category = "Done", Assignee = "Andrew", Tags = new string[] { "Docs" } },
        };
    }

    public ObservableCollection<KanbanModel> Cards { get; set; }
}
```

## Multiple Filters

| Situation | Rule |
|-----------|------|
| Several conditions on the **same field** | OR: a card matching any value is shown |
| Conditions on **different fields** | AND: a card must satisfy every field |
| Empty `Field` or `null` `Value` | Never matches |

You do not need to clear `Filters` before adding conditions.

```csharp
// Nancy OR Andrew
this.kanban.Filters.Add(new KanbanFilterCriteria { Field = "Assignee", Value = "Nancy" });
this.kanban.Filters.Add(new KanbanFilterCriteria { Field = "Assignee", Value = "Andrew" });
```

```csharp
// Assigned to Nancy AND has a tag containing "Bug"
this.kanban.Filters.Add(new KanbanFilterCriteria { Field = "Assignee", Value = "Nancy" });
this.kanban.Filters.Add(new KanbanFilterCriteria { Field = "Tags", Value = "Bug", Match = KanbanFilterMatch.Contains });
```

## Combine with Searching

Filters and search are independent. A card is shown only when it matches `SearchText` and satisfies `Filters`.

```csharp
this.kanban.Filters.Add(new KanbanFilterCriteria { Field = "Assignee", Value = "Nancy" });
this.kanban.SearchText = "login";
```

## Clear Filters

`ClearFilters()` does not change `SearchText`. To reset both, call both methods.

```csharp
this.kanban.ClearFilters();
this.kanban.ClearSearch();
```

## Observe Filter Changes

```csharp
this.kanban.Filters.CollectionChanged += OnFiltersCollectionChanged;

private void OnFiltersCollectionChanged(object sender, NotifyCollectionChangedEventArgs e)
{
    // Update the status of the filters here.
}
```

## Behavior

- Matching cards stay in their original columns and swim lanes.
- `ItemsSource` and card data are not modified.
- A card moved to another column by drag and drop stays visible while the filter is active.
- A field that does not exist on the data model never matches.

## Gotchas

- `Equals` is case-sensitive, `Contains` is not. Use `Contains` when casing may differ.
- Do not assign a new collection to `Filters`. It is read-only.
- Custom predicates and user-defined filter expressions are not supported. Use `Field`, `Value` and `Match` only.
- A condition with a `null` `Value` hides every card, because it never matches.
- Filters do not clear when search is cleared, and the reverse.

## Related

- [searching.md](searching.md)
- [virtualization.md](virtualization.md): filtering reduces the number of displayed cards on large boards
- [swimlanes.md](swimlanes.md)

# Searching Cards in WPF Kanban

Search hides every card that does not contain the text you enter. Matching cards stay in their original column and swim lane. Search changes only what is displayed. The `ItemsSource` collection is never modified.

## Overview

**Purpose:** Find cards by text across one or more card fields
**Members:** `SearchText`, `SearchFields`, `ClearSearch()`
**Default:** `SearchText` is `string.Empty`, so all cards are shown
**Events:** None. React in the view model setter or in the input control's event.

## When to Use

- The board has more cards than a user can scan by eye
- You need a search box above the board
- You want to search fields beyond `Title` and `Description`, such as `Assignee` or `Tags`

Use [filtering](filtering.md) instead when you need exact field values, such as "all cards assigned to Nancy".

## Members

| Member | Type | Purpose |
|--------|------|---------|
| `SearchText` | string | Text to search for. Default `string.Empty`. Dependency property, so it can be bound. |
| `SearchFields` | collection of strings | Card fields that take part in the search. Default contains `Title` and `Description`. |
| `ClearSearch()` | method | Resets `SearchText` to `string.Empty` and shows all cards. |

## Step 1: Add a Search Box

Assign the text to `SearchText` each time the input changes. The cards update on every change.

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="*"/>
    </Grid.RowDefinitions>
    <Grid.DataContext>
        <local:ViewModel/>
    </Grid.DataContext>
    <TextBox x:Name="searchBox"
             Margin="10"
             ToolTip="Search cards"
             TextChanged="OnSearchTextChanged"/>
    <kanban:SfKanban x:Name="kanban"
                     Grid.Row="1"
                     SearchText=""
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
private void OnSearchTextChanged(object sender, TextChangedEventArgs e)
{
    this.kanban.SearchText = this.searchBox.Text;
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

## Search from Code

```csharp
// Search
this.kanban.SearchText = "bug";

// Update the result with new text
this.kanban.SearchText = "payment";

// Clear (same result as assigning string.Empty)
this.kanban.ClearSearch();
```

## Choose the Search Fields

By default only `Title` and `Description` are searched. Assign field names to `SearchFields` to change that. Names must match property names on your data model. They work with `KanbanModel` and with custom models.

```csharp
this.kanban.SearchFields = new List<string> { "Title", "Description", "Assignee", "Tags" };
this.kanban.SearchText = "nancy";
```

A card is shown when any one listed field contains the text.

## Bind SearchText to a View Model

```xml
<kanban:SfKanban x:Name="kanban"
                 SearchText="{Binding SearchKeyword}"
                 ItemsSource="{Binding Cards}"
                 ColumnMappingPath="Category"
                 AutoGenerateColumns="False">
    <kanban:KanbanColumn Title="Open" Categories="Open"/>
    <kanban:KanbanColumn Title="In Progress" Categories="In Progress"/>
    <kanban:KanbanColumn Title="Done" Categories="Done"/>
</kanban:SfKanban>
```

```csharp
public class SearchViewModel : ViewModel, INotifyPropertyChanged
{
    private string searchKeyword = string.Empty;

    public event PropertyChangedEventHandler PropertyChanged;

    public string SearchKeyword
    {
        get { return this.searchKeyword; }
        set
        {
            this.searchKeyword = value;
            this.PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(SearchKeyword)));
        }
    }
}
```

To react to a search change, put your code in the `SearchKeyword` setter or in the input control's event (for example `TextChanged`). The Kanban raises no search event.

## Behavior

| Topic | Behavior |
|-------|----------|
| Case | Not case-sensitive. `BUG` matches `bug` and `Bug`. |
| Match type | Partial. `pay` matches `Payment API`. |
| Collection fields | For fields such as `Tags`, a card matches when any entry contains the text. |
| Missing fields | Fields not on the data model are ignored. |
| Columns | Matching cards stay in their column. Columns with no match show no cards. |
| Drag and drop | A card moved to another column stays visible while the search is active. |
| Filters | A card must match both the search and the [filters](filtering.md). `ClearSearch()` does not clear filters. |

## Gotchas

- An empty `SearchFields` collection means no card matches an active search. Do not clear it unless you want an empty board.
- A misspelled field name is ignored without an error, so check names when results look wrong.
- Search does not change `ItemsSource`. Do not look for removed items in the collection.
- With swim lanes, search still applies. See [swimlanes.md](swimlanes.md).

## Related

- [filtering.md](filtering.md) for exact-value conditions
- [virtualization.md](virtualization.md) for large boards
- [getting-started.md](getting-started.md) for board setup

---
name: syncfusion-wpf-kanban-board
description: Implement Syncfusion WPF Kanban (SfKanban) control for workflow visualization and task management. Use this when building agile project tracking interfaces, workflow boards, or task management systems. This skill covers card configuration, card selection with multi-card drag-and-drop, column management and reordering, swim lanes, WIP limits, drag-and-drop functionality, workflows, sorting, searching, filtering, layout virtualization for large boards, and event handling.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
---

# Implementing Syncfusion WPF Kanban (SfKanban)

This skill provides comprehensive guidance for implementing the Syncfusion® WPF Kanban (SfKanban) control, a powerful visual workflow management system that displays tasks as cards organized across columns representing different workflow stages.

## When to Use This Skill

Use this skill **immediately** when:
- User wants to create a Kanban board for task or project management
- Building workflow visualization systems (to-do, in-progress, done)
- Implementing agile project tracking boards
- Need work-in-progress (WIP) limits per workflow stage
- Creating task boards with drag-and-drop functionality
- Organizing tasks by teams, projects, or custom criteria using swim lanes
- Managing software development workflows or issue tracking systems
- Need to visualize task status across multiple stages

## Component Overview

The Syncfusion WPF Kanban (SfKanban) provides an efficient way to visualize workflows at each stage of completion. It offers:

**Core Features:**
- **Cards**: Visual representation of tasks with title, description, tags, images, and priority indicators
- **Columns**: Organize work into workflow stages (e.g., Open, In Progress, Done)
- **Swim Lanes**: Group cards by projects, teams, users, or custom categories
- **Work-in-Progress (WIP) Limits**: Set minimum/maximum task limits per column to prevent overload
- **Drag and Drop**: Intuitive card movement between columns and swim lanes, multi-card (bulk) drag-and-drop
- **Card Selection**: Single and multiple card selection with customizable selected card appearance
- **Column Reordering**: Drag-and-drop reordering of columns
- **Workflows**: Define allowed card transitions between specific states
- **Sorting**: Organize cards within columns by priority, date, or custom fields
- **Searching**: Hide cards that do not contain the search text (`SearchText`, `SearchFields`, `ClearSearch`)
- **Filtering**: Show cards that match field conditions (`Filters`, `KanbanFilterCriteria`, `KanbanFilterMatch`, `ClearFilters`)
- **Virtualization**: Layout virtualization for columns with many cards (`EnableVirtualization`)
- **Events**: Rich event model for card interactions (tap, drag, drop)
- **Customization**: Extensive template support for cards, headers, and swim lanes
- **Theming**: Built-in light and dark themes with system integration
- **Localization & RTL**: Support for multiple languages and right-to-left rendering

## Documentation and Navigation Guide

### Getting Started

📄 **Read:** [references/getting-started.md](references/getting-started.md)

Use when user needs:
- Initial setup and installation via NuGet
- Creating basic Kanban board
- Understanding ItemsSource binding
- Using default KanbanModel vs custom data models
- Setting up auto-generated or manual columns
- Applying themes, localization, and RTL support

### Cards Configuration

📄 **Read:** [references/cards.md](references/cards.md)

Use when user needs:
- Understanding card structure and properties
- Customizing card appearance with CardTemplate
- Working with card indicators and tags
- Implementing conditional card templates (CardTemplateSelector)
- Enabling and customizing card tooltips
- Selecting single or multiple cards (CardSelectionType)
- Multi-card drag-and-drop for bulk task movement
- Customizing selected card appearance (SelectedBorderBrush)
- Retrieving selected cards programmatically (GetSelectedCards)
- Troubleshooting card display issues

### Columns Management

📄 **Read:** [references/columns.md](references/columns.md)

Use when user needs:
- Configuring column widths (minimum, maximum, exact)
- Auto-generating vs manually defining columns
- Mapping categories to columns
- Customizing column headers
- Expanding/collapsing columns programmatically
- Enabling/disabling drag-and-drop per column
- Enabling column reordering with drag-and-drop (AllowColumnReorder)
- Setting up multi-category columns
- Configuring WIP (Work-in-Progress) limits with visual indicators
- Customizing drag/drop placeholder appearance

### Swim Lanes Organization

📄 **Read:** [references/swimlanes.md](references/swimlanes.md)

Use when user needs:
- Grouping cards by teams, projects, or users
- Enabling and configuring swim lanes
- Mapping swim lane properties (SwimlaneKey)
- Customizing swim lane header appearance
- Creating hierarchical card organization
- Implementing team-based or project-based views

### Workflows and Transitions

📄 **Read:** [references/workflows.md](references/workflows.md)

Use when user needs:
- Defining allowed card transitions between columns
- Restricting card movement between specific states
- Implementing workflow validation rules
- Preventing drag-and-drop to specific columns
- Creating state machine-like workflows
- Managing complex workflow transitions

### Card Sorting

📄 **Read:** [references/sorting.md](references/sorting.md)

Use when user needs:
- Sorting cards within columns by priority, date, or custom fields
- Implementing custom field sorting (ascending/descending)
- Setting up index-based sorting for precise positioning
- Dynamically updating sort order after drag-and-drop
- Refreshing column display after sorting changes
- Understanding sorting with custom data models

### Searching Cards

📄 **Read:** [references/searching.md](references/searching.md)

Use when user needs:
- A search box that hides cards that do not match the text
- Searching fields beyond Title and Description (SearchFields)
- Clearing the search (ClearSearch)
- Binding SearchText to a view model
- Combining search with filters

### Filtering Cards

📄 **Read:** [references/filtering.md](references/filtering.md)

Use when user needs:
- Showing only cards for an assignee, tag or other field value
- Building conditions with KanbanFilterCriteria and KanbanFilterMatch (Equals, Contains)
- Combining several conditions (OR on the same field, AND across fields)
- Clearing filters (ClearFilters)
- Observing filter changes through Filters.CollectionChanged

### Virtualization

📄 **Read:** [references/virtualization.md](references/virtualization.md)

Use when user needs:
- Faster scrolling and drag-and-drop with hundreds or thousands of cards
- Enabling layout virtualization (EnableVirtualization)
- Knowing which scenarios are supported or unsupported (swim lanes)
- Performance guidance for large boards

### Events and Interactions

📄 **Read:** [references/events.md](references/events.md)

Use when user needs:
- Handling card tap events (CardTapped)
- Responding to drag events (CardDragStarting, CardDragOver)
- Processing card drop events (CardDrop)
- Implementing MVVM commands (CardTappedCommand)
- Accessing event arguments and card data
- Preventing or customizing drag-and-drop behavior
- Handling card selection events (CardSelected, CardDeselected)
- Handling column reordering events (ColumnDragStarting, ColumnDragOver, ColumnDrop)
- Implementing business logic on card interactions

## Quick Start Example

### Basic Kanban Setup

```xml
<Window xmlns:kanban="clr-namespace:Syncfusion.UI.Xaml.Kanban;assembly=Syncfusion.SfKanban.WPF">
    <kanban:SfKanban x:Name="kanban" 
                     ItemsSource="{Binding TaskDetails}">
        <kanban:SfKanban.DataContext>
            <local:ViewModel/>
        </kanban:SfKanban.DataContext>
    </kanban:SfKanban>
</Window>
```

### ViewModel with KanbanModel

```csharp
using Syncfusion.UI.Xaml.Kanban;

public class ViewModel
{
    public ObservableCollection<KanbanModel> TaskDetails { get; set; }

    public ViewModel()
    {
        TaskDetails = new ObservableCollection<KanbanModel>
        {
            new KanbanModel
            {
                Title = "UWP Issue",
                ID = "651",
                Description = "Fix crosshair label template issue",
                Category = "Open",
                ColorKey = "High",
                Tags = new string[] { "Bug Fixing" }
            },
            new KanbanModel
            {
                Title = "Kanban Feature",
                ID = "25678",
                Description = "Implement drag and drop support",
                Category = "In Progress",
                ColorKey = "Normal",
                Tags = new string[] { "New Feature" }
            }
        };
    }
}
```

### Manual Column Definition

```xml
<kanban:SfKanban AutoGenerateColumns="False" 
                 ItemsSource="{Binding TaskDetails}">
    <kanban:KanbanColumn Title="To Do" Categories="Open" />
    <kanban:KanbanColumn Title="In Progress" Categories="In Progress" />
    <kanban:KanbanColumn Title="Done" Categories="Done" />
</kanban:SfKanban>
```

## Common Patterns

### Pattern 1: Auto-Generated Columns

**When:** User wants quick setup with columns generated from data

```csharp
// Columns automatically generated from Category property values
kanban.AutoGenerateColumns = true;
kanban.ItemsSource = viewModel.TaskDetails;
```

**Result:** Columns created automatically based on unique Category values in data

### Pattern 2: WIP Limits with Visual Indicators

**When:** User needs to limit tasks per stage and show visual feedback

```xml
<kanban:KanbanColumn Title="In Progress" 
                     Categories="In Progress"
                     MinimumLimit="2" 
                     MaximumLimit="5" />
```

**Result:** 
- Error bar shows red when count exceeds MaximumLimit
- Error bar shows yellow when count is below MinimumLimit
- Helps prevent workflow bottlenecks

### Pattern 3: Custom Card Template

**When:** User needs custom card appearance beyond default

```xml
<kanban:SfKanban.CardTemplate>
    <DataTemplate>
        <Border Background="#F3CFCE" 
                BorderThickness="1" 
                CornerRadius="3">
            <StackPanel Margin="10">
                <TextBlock Text="{Binding Title}" 
                          FontWeight="Bold" 
                          FontSize="14" />
                <TextBlock Text="{Binding Description}" 
                          FontSize="12" 
                          TextWrapping="Wrap" />
            </StackPanel>
        </Border>
    </DataTemplate>
</kanban:SfKanban.CardTemplate>
```

**DataContext:** KanbanModel instance

### Pattern 4: Swim Lanes by Team

**When:** User wants to organize cards by teams or projects

```xml
<kanban:SfKanban SwimlaneKey="Assignee" 
                 ItemsSource="{Binding TaskDetails}">
    <!-- Cards grouped by Assignee property -->
</kanban:SfKanban>
```

**Result:** Horizontal swim lane rows, one per unique Assignee value

### Pattern 5: Workflow Restrictions

**When:** User wants to enforce specific card transition rules

```xml
<kanban:SfKanban.Workflows>
    <kanban:KanbanWorkflow Category="Open">
        <kanban:KanbanWorkflow.AllowedTransitions>
            <x:String>In Progress</x:String>
        </kanban:KanbanWorkflow.AllowedTransitions>
    </kanban:KanbanWorkflow>
    <kanban:KanbanWorkflow Category="In Progress">
        <kanban:KanbanWorkflow.AllowedTransitions>
            <x:String>Done</x:String>
            <x:String>Won't Fix</x:String>
        </kanban:KanbanWorkflow.AllowedTransitions>
    </kanban:KanbanWorkflow>
</kanban:SfKanban.Workflows>
```

**Result:** 
- Cards in "Open" can only move to "In Progress"
- Cards in "In Progress" can only move to "Done" or "Won't Fix"
- Prevents invalid state transitions

### Pattern 6: Custom Data Model

**When:** User has existing data model, not using KanbanModel

```csharp
// Custom model
public class TaskDetails
{
    public string Title { get; set; }
    public string Description { get; set; }
    public string Status { get; set; }
}

// XAML
<kanban:SfKanban ItemsSource="{Binding Tasks}"
                 ColumnMappingPath="Status">
    <kanban:SfKanban.CardTemplate>
        <!-- Define custom template -->
    </kanban:SfKanban.CardTemplate>
</kanban:SfKanban>
```

**Important:** Must define CardTemplate when using custom model

### Pattern 7: Multi-Card Selection with Bulk Drag-Drop

**When:** User needs to select multiple cards and move them together between stages

```xml
<kanban:SfKanban CardSelectionType="Multiple"
                 ItemsSource="{Binding TaskDetails}">
    <kanban:SfKanban.CardStyle>
        <kanban:KanbanCardStyle SelectedBorderBrush="Blue"
                                HoverBorderBrush="LightGray"/>
    </kanban:SfKanban.CardStyle>
</kanban:SfKanban>
```

**Result:**
- <kbd>Ctrl</kbd> + <kbd>Click</kbd> adds/removes individual cards from selection
- <kbd>Shift</kbd> + <kbd>Click</kbd> selects a range of cards within the same column
- Dragging any selected card moves all selected cards as a single operation
- Relative order of selected cards is preserved after the drop
- Invalid workflow transitions cancel the entire drag operation

**Retrieve selection in code:**
```csharp
var selectedCards = kanban.GetSelectedCards();
```

### Pattern 8: Column Reordering

**When:** User needs to rearrange workflow stages at runtime

```xml
<kanban:SfKanban AllowColumnReorder="True"
                 AutoGenerateColumns="False"
                 ItemsSource="{Binding TaskDetails}">
    <kanban:KanbanColumn Title="To Do" Categories="Open" />
    <kanban:KanbanColumn Title="In Progress" Categories="In Progress" />
    <kanban:KanbanColumn Title="Done" Categories="Done" />
</kanban:SfKanban>
```

**Result:**
- Dragging a column header moves the entire column (header and cards)
- Column inserted at drop position, shifting other columns
- Disable by leaving `AllowColumnReorder` unset (default: false)

### Pattern 9: Search Cards

**When:** User needs a search box over the board

```xml
<TextBox x:Name="searchBox" TextChanged="OnSearchTextChanged"/>
<kanban:SfKanban x:Name="kanban" ItemsSource="{Binding Cards}"/>
```

```csharp
private void OnSearchTextChanged(object sender, TextChangedEventArgs e)
{
    kanban.SearchText = searchBox.Text;
}

// Search more fields, then clear
kanban.SearchFields = new List<string> { "Title", "Description", "Assignee", "Tags" };
kanban.ClearSearch();
```

**Result:** Non-matching cards are hidden. The search is not case-sensitive and matches part of a value. `ItemsSource` is not changed.

### Pattern 10: Filter Cards

**When:** User needs to show cards by field value

```csharp
kanban.Filters.Add(new KanbanFilterCriteria { Field = "Assignee", Value = "Nancy" });
kanban.Filters.Add(new KanbanFilterCriteria { Field = "Tags", Value = "Bug", Match = KanbanFilterMatch.Contains });

kanban.ClearFilters();
```

**Result:**
- Conditions on the same field combine with OR
- Conditions on different fields combine with AND
- Add to `Filters`. Do not assign a new collection

### Pattern 11: Virtualization for Large Boards

**When:** Columns hold hundreds or thousands of cards

```xml
<kanban:SfKanban EnableVirtualization="True"
                 ItemsSource="{Binding Cards}" />
```

**Result:** Only cards near the visible area are measured and arranged. It has no effect when swim lanes are configured.

## Key Properties

### SfKanban Properties

| Property | Type | Purpose | When to Use |
|----------|------|---------|-------------|
| `ItemsSource` | object | Data source for cards | Always (required) |
| `AutoGenerateColumns` | bool | Auto-create columns from Category | Quick setup vs custom control |
| `Columns` | Collection | Manual column definitions | When AutoGenerateColumns = false |
| `ColumnMappingPath` | string | Property for column categorization | Custom models (default: "Category") |
| `SwimlaneKey` | string | Property for swim lane grouping | Organizing by teams/projects |
| `CardTemplate` | DataTemplate | Custom card appearance | Custom data models or styling |
| `ColumnHeaderTemplate` | DataTemplate | Custom column header | Branding or additional info |
| `SwimlaneHeaderTemplate` | DataTemplate | Custom swim lane header | Custom swim lane display |
| `MinColumnWidth` | double | Minimum column width | Responsive layouts |
| `MaxColumnWidth` | double | Maximum column width | Controlling column size |
| `ColumnWidth` | double | Fixed column width | Uniform column sizing |
| `SortingMappingPath` | string | Property for sorting cards | Ordering cards by priority/date |
| `SortingOrder` | enum | Ascending or Descending | Sort direction |
| `Workflows` | Collection | Allowed card transitions | Workflow validation |
| `IndicatorColorPalette` | Collection | Color mapping for indicators | Priority/status colors |
| `IsToolTipEnabled` | bool | Enable card tooltips | Additional card info on hover |
| `CardSelectionType` | KanbanCardSelectionType | Card selection mode (Single, Multiple, None) | Single or multi-card selection |
| `AllowColumnReorder` | bool | Enable column drag-and-drop reordering (default: false) | User-defined column order |
| `SearchText` | string | Text used to search cards (default: empty) | Search box |
| `SearchFields` | collection of strings | Fields searched (default: Title, Description) | Searching Assignee, Tags, custom fields |
| `Filters` | ObservableCollection&lt;KanbanFilterCriteria&gt; | Active filter conditions (read-only property) | Filtering cards by field value |
| `EnableVirtualization` | bool | Layout virtualization (default: false) | Large columns without swim lanes |

### SfKanban Methods

| Method | Purpose |
|--------|---------|
| `ClearSearch()` | Resets SearchText and shows all cards |
| `ClearFilters()` | Removes all filter conditions |

### KanbanFilterCriteria Properties

| Property | Type | Purpose |
|----------|------|---------|
| `Field` | string | Card field to filter on (default: empty) |
| `Value` | object | Value to compare (default: null) |
| `Match` | KanbanFilterMatch | `Equals` (case-sensitive, default) or `Contains` (not case-sensitive) |

### KanbanColumn Properties

| Property | Type | Purpose | When to Use |
|----------|------|---------|-------------|
| `Title` | string | Column display name | Custom column titles |
| `Categories` | string | Comma-separated categories | Mapping data to column |
| `MinimumLimit` | int | WIP minimum limit | Workflow management |
| `MaximumLimit` | int | WIP maximum limit | Preventing overload |
| `AllowDrag` | bool | Enable dragging from column | Controlling card movement |
| `AllowDrop` | bool | Enable dropping to column | Restricting drops |
| `IsExpanded` | bool | Column collapsed/expanded state | UI state control |

### KanbanModel Properties

| Property | Type | Description | Display Location |
|----------|------|-------------|------------------|
| `Title` | string | Card heading | Top, bold text |
| `ID` | object | Unique identifier | Not displayed in default UI |
| `Description` | string | Detailed text | Below title |
| `Category` | object | Column assignment | Determines column placement |
| `Assignee` | string | Assigned person | Used for swim lane grouping |
| `ColorKey` | object | Priority/status key | Color bar on card |
| `Tags` | string[] | Labels/categories | Bottom of card |
| `ImageURL` | Uri | Avatar/icon | Right side of card |

## Common Use Cases

### 1. Software Development Task Board

**Scenario:** Track bugs and features through development stages

```xml
<kanban:SfKanban ItemsSource="{Binding Issues}">
    <kanban:KanbanColumn Title="Backlog" Categories="Open,New" />
    <kanban:KanbanColumn Title="In Development" 
                         Categories="In Progress" 
                         MaximumLimit="3" />
    <kanban:KanbanColumn Title="Testing" 
                         Categories="Testing" 
                         MaximumLimit="5" />
    <kanban:KanbanColumn Title="Done" 
                         Categories="Closed,Resolved" />
</kanban:SfKanban>
```

### 2. Team-Based Project Management

**Scenario:** Organize tasks by team members with swim lanes

```xml
<kanban:SfKanban SwimlaneKey="Assignee" 
                 ItemsSource="{Binding ProjectTasks}">
    <kanban:SfKanban.SwimlaneHeaderTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
                <Image Source="{Binding Image}" Width="30" Height="30"/>
                <TextBlock Text="{Binding Title}" Margin="10,0"/>
            </StackPanel>
        </DataTemplate>
    </kanban:SfKanban.SwimlaneHeaderTemplate>
</kanban:SfKanban>
```

### 3. Priority-Based Sorting

**Scenario:** Sort cards by priority within each column

```xml
<kanban:SfKanban SortingMappingPath="Priority"
                 SortingOrder="Descending"
                 ItemsSource="{Binding Tasks}"
                 CardDragEnd="OnCardDrop">
    <!-- Columns -->
</kanban:SfKanban>
```

```csharp
 private void OnCardDrop(object sender, KanbanDragEndEventArgs e)
 {
     kanban.RefreshKanbanColumn(e.TargetKey.ToString());
 }
```

### 4. Interactive Card Actions

**Scenario:** Handle card taps to show details dialog

```csharp
kanban.CardTapped += (s, e) => {
    var card = e.SelectedCard.DataContext as KanbanModel;
    var dialog = new TaskDetailsDialog(card);
    await dialog.ShowAsync();
};
```

## Troubleshooting

### Issue: Columns Not Showing

**Symptoms:** Kanban board is empty, no columns visible

**Solutions:**
1. Verify AutoGenerateColumns is true OR Columns are manually defined
2. Check ItemsSource is bound correctly
3. Ensure Category property has values in data
4. If using ColumnMappingPath, verify property exists in model

### Issue: Cards Not Displaying

**Symptoms:** Columns show but cards are missing

**Solutions:**
1. Check ItemsSource has data
2. Verify Category values match column Categories
3. If using custom model, ensure CardTemplate is defined
4. Check DataContext is set correctly

### Issue: Drag-and-Drop Not Working

**Symptoms:** Cannot move cards between columns

**Solutions:**
1. Verify AllowDrag=true on source column (default is true)
3. Ensure Workflows don't restrict the transition
4. Check if columns have correct Categories mapping

### Issue: WIP Limits Not Working

**Symptoms:** Visual indicators not showing for WIP limits

**Solutions:**
1. Verify MinimumLimit and/or MaximumLimit are set on columns
2. Check card count actually exceeds/is below limits
3. Ensure theme resources are loaded correctly

### Issue: Swim Lanes Not Grouping

**Symptoms:** All cards in single row, no swim lanes

**Solutions:**
1. Verify SwimlaneKey property is set
2. Check mapped property exists in data model
3. Ensure property has varying values in data
4. If using KanbanModel, default is "Assignee"

### Issue: Sorting Not Applied

**Symptoms:** Cards not sorted after drag-and-drop

**Solutions:**
1. Call RefreshKanbanColumn() in CardDrop event
2. Verify SortingMappingPath is set to valid property
3. Check property type is sortable (string, int, DateTime, etc.)
4. Ensure SortingOrder is specified (Ascending/Descending)

### Issue: Search Shows No Cards

**Symptoms:** Board is empty after typing in the search box

**Solutions:**
1. Check SearchFields is not empty (an empty collection matches nothing)
2. Check field names match the data model property names (unknown fields are ignored)
3. Check active Filters (a card must match both search and filters)

### Issue: Filter Hides Every Card

**Symptoms:** Board is empty after adding a filter

**Solutions:**
1. Check Field matches a property on the data model
2. Check Value is not null (a null Value never matches)
3. Use `KanbanFilterMatch.Contains` when casing may differ (`Equals` is case-sensitive)
4. Call ClearFilters() and ClearSearch() to reset both

### Issue: Virtualization Has No Effect

**Symptoms:** Scrolling is still slow with EnableVirtualization="True"

**Solutions:**
1. Remove swim lanes. Virtualization is not applied when SwimlaneKey is configured
2. Remember it reduces layout work only. Memory use is unchanged because all cards are created

## Best Practices

1. **Use KanbanModel for Quick Start**: Built-in model with default card UI saves development time
2. **Custom Models Require Templates**: Always define CardTemplate when using custom data models
3. **Set WIP Limits**: Implement MinimumLimit/MaximumLimit to prevent workflow bottlenecks
4. **Handle CardDrop for Sorting**: Call RefreshKanbanColumn() after drop when using sorting
5. **Use Workflows for Validation**: Prevent invalid state transitions with Workflows property
6. **Optimize Column Width**: Set MinColumnWidth/MaxColumnWidth for responsive layouts
7. **Leverage Swim Lanes**: Group cards by logical categories (teams, projects, priorities)
8. **Customize Indicators**: Define IndicatorColorPalette for clear visual prioritization
9. **Enable Tooltips**: Set IsToolTipEnabled=true for additional card information
10. **Test Themes**: Verify appearance in both light and dark modes

## Edge Cases and Gotchas

**Multiple Categories per Column:**
- Use comma-separated values: `Categories="Open,New,Backlog"`
- All matching cards appear in single column

**Custom Model Requirements:**
- MUST define CardTemplate (default template requires KanbanModel)
- MUST set ColumnMappingPath if not using "Category" property name
- DataContext for template is your custom model instance

**Workflow Restrictions:**
- Empty AllowedTransitions = no drops allowed
- Not defining workflow for a category = allows all transitions
- Workflow Category must match exact Category value in data

**Sorting with Drag-Drop:**
- Sorting doesn't auto-apply after drop
- Must manually call RefreshKanbanColumn() in CardDrop event
- Index-based sorting requires custom implementation in event handlers

**Swim Lane Grouping:**
- Default swim lane key is "Assignee" for KanbanModel
- Custom models must set SwimlaneKey explicitly
- Null or empty values create single "ungrouped" swim lane

**Searching and Filtering:**
- Neither changes `ItemsSource`; they only change which cards are displayed
- A card must match both `SearchText` and `Filters` to be shown
- `ClearFilters()` does not clear the search, and `ClearSearch()` does not clear filters
- `Filters` is read-only: add to it instead of assigning
- Same-field conditions combine with OR, different-field conditions with AND
- No search or filter events exist; use the view model setter or `Filters.CollectionChanged`
- A card dragged to another column stays visible while a search or filter is active

**Virtualization:**
- Not applied when swim lanes are configured
- Data virtualization is not supported; all items are still created in memory
- Dragged card and its drop placeholder are always laid out
- Scroll bar thumb size may change slightly when card heights vary

---
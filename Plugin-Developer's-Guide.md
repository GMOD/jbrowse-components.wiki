This is an overview of how JBrowse 2 plugins work, and how to write them.

# Plugins

A plugin is a package of "pluggable types", which are the fundamental building blocks that are used to build JBrowse applications.

# Pluggable Types

## Views
a self-contained visualization of data. Many views have tracks (LinearGenomeView, CircularView), but some do not (SpreadsheetView). Some views contain other views within themselves. For example, BreakpointSplitView contains two or more LinearGenomeViews that it draws connections between.

## Data adapters (Adapters)
## Connections
## Tracks 
## Renderers
## Drawer Widgets
## Menu Bars

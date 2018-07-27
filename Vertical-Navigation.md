# Vertical Navigation
The Vertical Navigation component provides global site-wide navigation supporting a one or two level information architecture.

## Usage
Use this component when your primary navigation consists of more than 3-5 items and/or you require multiple levels of navigation (i.e. primary and secondary categories). If you application has a simple navigation structure with only 5 primary items or less, a Horizontal Primary Menu is recommended.

Vertical Navigation always resides in the left-hand sidebar of the page and can be collapsed in situations where the user wants to maximize horizontal screen area. If a third level of navigation is needed, Vertical Navigation can be combined with a Tertiary Navigation component within the body of the page to support up to three levels of information hierarchy. 

## Behavior

![2-level vertical navigation annotated](img/vertical-nav-2-level.png)

| No. | Element | on_Click
| -- | -- | -- | -- |
| 1 | Menu Toggle | Show or Hide sidebar |
| 2 | Primary Menu Item (no children) | Go to this page and make this item active/selected and set previously selected item to inactive. |
| 3 | Primary Menu Item (with children) | Show/hide children (secondary menu) |
| 4 | Secondary Menu Item | Go to this page and make this item active/selected and set any previously selected secondary item to inactive. Also set the state of the parent primary item to selected (if not already selected) and set previously selected primary item to inactive. |

### Defaults
Upon loading the menu for the first time, the first primary menu item should be selected (and displayed). If this item has children, it should be shown in the open state with the first secondary page will be selected (and displayed).


## Styling
_(Optional)
If there are styling considerations that may not be obvious from looking at the implementation examples, they should be explained here._

## Content
_(optional)
Provide content standards and writing suggestions for this component or pattern to help designers and developers deliver consistent and thoughtful content. You can include guidelines, messaging standards, or similar best practices specific to this component or pattern.This will extend
   any general terminology and wording best practices to provide component specific guidance._
* Editorial guidelines for labeling and message text
* Length restrictions and/or what to do if text overflows
* Localization considerations

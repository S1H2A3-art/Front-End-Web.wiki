# Glossary

- **UI Design:** Design that concerns with what the user interacts with within a software

### Dimensions of UI design

- **Controls:** individual elements of a user interface that performs a singular function. A function can be simply displaying information 
(buttons, icons, text, etc)
- **Patterns:** individual VI controls can be abstracted and organized into groups with various goals: ex. Header (for important controls), Image grid, thumbnails, etc
- **Design Principles:** rules to follow to make the visuals effective. Some important principles are: Contrast, Hierarchy, Proximity, and alignment
- **Template:** Similar interfaces with redictable qualities across the entire application for a more coherent interaction

# Controls

## Input Controls

### _Button_

- use for important actions
- "big, readable, obvious, and extremely easy to use"

**Principles**

- the more you add, the less effective of each
- set button that is most likely selected as default (primary)
- use buttons for unique operations
- add enough space between buttons
- use verb or verb phrase in title-style capitalization for button label
- add ... to label if it links to somewhere else
- immediate reaction to button press
- same width in between multiple adjacent buttons
- don't make a destructive function the default button
- keep labels short

### _Text Input Field_

- requesting free-form input from user (username, password, comment, search, chat, etc)
- avoid using if the output is constrained and the form/content of the predictable in advance: method of payment, country, etc

**Principles**

- length of input field matches expected input length
- clearly indicate its state (enabled/disabled, empty/filled, valid/invalid)
- placeholder text hinting what to input, it should disappear when user starts typing
- use input mask or flexible inputs instead of breaking distinct sections of an input (phone number into different input fields)
- use text area control for longer texts (multi-line)

### _Dropdown Menu_

- provides a list of items to select from
- present large number of options using little space
- controls input syntax
- however, difficult for user to select items precisely from a long list of items. In this scenario, use combo box or autocomplete text field
- optimal number of items is between 7 and 15

**Principles**

- order items logically
- if applicable, set to meaningful default selection. Otherwise, default to no selection
- make each dropdown menu isolated
- placeholder text hints what items to select other types
- categorized
- with customizable values
- enables multi-selecting

### _Radio Button and Checkbox_

- both show all items at once (takes up more space)
- use when there is only a few items (no more than 8)
- radio buttons allow for only one valid selection out of the selections
- checkboxes support zero or more selections

**Principles**

- use labels for categories of items and for each item inside
- use vertical alignment in most cases for readability
- shouldn't perform an action
- tap label should also activate it

**Radio Button Principles**

- always select an option be default

**Checkbox principles**
- use positive language

## Navigation Controls

### _Links_

- embedded within text
- doesn't interupt the user's flow

**Principles**

- visually distinct
- used different color for visited links
- link text should convey information
- use for navigation
- indicate with a small icon if the link takes you to another site

### _Tabs_

- focuses on a subset of content
- makes other content hidden
- familiar and consistent

**Principles**

- only use tabs when there are up to 5 tabs on mobile or less than 7 on desktop
- each tab should be equal in the hierarchy
- tabs should be independent
- most important tab as the first tab
- add text labels to reduce ambiguity
- use verticle tabs if there are too many tabs

### _Breadcrumb_

- show users where they are
- allow them to navigate up the hierarchy
- requires little space
- use when no visible way to navigate back
- not ideal for very deep hierarchies

**Principles**

- include current page as last item. Don't link it.
- use ">" or "/" to separate the links
- show site's hierarchy instead of the user's path
- place it above content and below primary navigation

### _Vertical Navigation (Sidebar)_

- showing persistent structure
- allow the user to stay in the same screen while moving between different items
- use when there are many items or when the items are customizable
- not ideal for devices with limited horizontal space

**Principles**

- use titles to group related items
- keep link short
- maintain 2 layers or less of the hierarchy
- location should be consistent

### _Menu Bar_

- allow navigating using categories and sub-categories
- use for primary navigation only
- use if there aren't too many categories
- avoid going deeper than one level

**Principles**

- make title as short as possibly
- use only text for titles
- separate distinct groups of items With separator lines
- structure it not according to the structure of the hierarchy but based on how convenient it is for users
- use a or fewer top-level categories
- invite action
- make items large and separated from each other
- use mega menu if there are more than 6 links within a menu

### _Accordion_

- show user the navigation hierarchy
- used only when there are more than 2 main section each with z or more sub-sections
- less than 10 main sections
- only show two levels

**Principles**

- only one panel should expand at a time
- expand only through click or touch
- start with first panel expanded

## Output Controls

### _Validation_

- tell users if they are doing the right/wrong thing, or suggest improvements
- recover user from errors

**Principles**

- only show validation messages after user has interacted with the field
- try to validate in real-time
- suggest ways to fix the errors

### _Tooltip_

- provide basic information with interupting experienced users
- "If the information is available elsewhere in the same experience, you do not need a tooltip. "(where there are only icons)
- supplementary information
- assume user will not read them

**Principles**

- only show plain text
- use title attribute
- explain the action of a control by starting with a Week
- max 60-75 characters
- should not obscure the object
- delay before the tooltip pops up
- show for 10 seconds or if mouse moves away

### _Alert_

- interruptive and require action to proceed
- overuse will be overwhelming
- use for awareness, error prevention, imminent problem, risky action confirmation, unintended consequence confirmations, or clarifications

**Principles**

- explain the situation and provide a way to handle the situation
- use 2 buttons
- use clear language
- default butten corresponds to described action
- easy to dismiss

### _Data Tables_

- show numerical data or list of objects
- used only when there are more than 3 columns

**Principles**

- click on column heading to sort table view
- show down arrow in natural sort order after clicking once
- left-align text and right-align numbers
- provide ability to see detailed information
- provide ability to search for long tables
- indicate when only a subset of information is shown

### _Icon_

- help user identify things quickly
- most use is encouraged unless It causes ambiguity

**Principles**

- use arrows to imply spatial relations
- avoid using text
- follow conventions
- accompany icon with text unless icon is universally recognized

# Patterns

- formulas that are known to work well within given context

## Design Pattern Model

**Pattern Name (and description)**

- name 
- explanation of its components

**Problem**

- what problem this pattern solves

**Solution**

- how it solves the problem

**Context**

- when to use

**Recommendations**

-additional information

**Examples**

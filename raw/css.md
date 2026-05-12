### What is Flexbox?

Flexbox (Flexible Box Layout) is a CSS layout module designed to align and distribute space among items in a container, even when their size is unknown or dynamic. It allows you to create complex layouts with less code and provides greater control over alignment, direction, and order of items within a container.

### 1. display: flex

Defines an element as a flex container, enabling flexbox layout for its children.  
This property makes it possible to use flexbox properties on the child elements to control their alignment, direction, and distribution.

- **Example:** `display: flex;`
    - This turns the container into a flex container.
- **Values:**
    - `flex`: Turns the element into a block-level flex container.
    - `inline-flex`: Turns the element into an inline-level flex container.
    - **Default value:** `block` (for the display property in general)

### 2. justify-content

Aligns flex items along the main axis, which is horizontal by default.  
This property helps control the distribution of space between and around flex items within a container.

- **Example:** `justify-content: center;`
    - This centers items along the main axis.
- **Values:**
    - `flex-start`: Aligns items at the start of the main axis.
    - `flex-end`: Aligns items at the end of the main axis.
    - `center`: Centers items along the main axis.
    - `space-between`: Distributes items evenly with the first item at the start and the last item at the end.
    - `space-around`: Distributes items evenly with equal space around them.
    - `space-evenly`: Distributes items evenly with equal space between them.
    - **Default value:** `flex-start`

### 3. flex-direction

Defines the direction in which flex items are placed within the flex container.  
This property determines whether the items are displayed in rows or columns, and can also reverse the order.

- **Example:** `flex-direction: column;`
    - This arranges items in a column.
- **Values:**
    - `row`: Default direction, items are placed in a row.
    - `row-reverse`: Items are placed in a row in reverse order.
    - `column`: Items are placed in a column.
    - `column-reverse`: Items are placed in a column in reverse order.
    - **Default value:** `row`

### 4. flex-wrap

Specifies whether flex items should wrap onto multiple lines when they overflow the container.  
This property helps manage the layout when there are too many items to fit in one line.

- **Example:** `flex-wrap: wrap;`
    - This allows items to wrap onto multiple lines if necessary.
- **Values:**
    - `nowrap`: Items do not wrap.
    - `wrap`: Items wrap onto multiple lines.
    - `wrap-reverse`: Items wrap onto multiple lines in reverse order.
    - **Default value:** `nowrap`

### 5. align-items

Aligns flex items along the cross-axis, which is vertical by default.  
This property is used to control the alignment of items within the flex container's cross-direction.

- **Example:** `align-items: stretch;`
    - This stretches items to fill the container's cross-axis.
- **Values:**
    - `flex-start`: Aligns items at the start of the cross-axis.
    - `flex-end`: Aligns items at the end of the cross-axis.
    - `center`: Centers items along the cross-axis.
    - `baseline`: Aligns items' baselines.
    - `stretch`: Stretches items to fill the container.
    - **Default value:** `stretch`

### 6. align-self

Aligns a single flex item along the cross-axis within its flex container.  
This property allows individual items to override the alignment set by `align-items`.

- **Example:** `align-self: center;`
    - This centers the item within its flex container along the cross-axis.
- **Values:**
    - `auto`: Inherits the alignment from the parent container.
    - `flex-start`: Aligns the item at the start of the cross-axis.
    - `flex-end`: Aligns the item at the end of the cross-axis.
    - `center`: Centers the item along the cross-axis.
    - `baseline`: Aligns the item's baseline with the parent’s baseline.
    - `stretch`: Stretches the item to fill the container.
    - **Default value:** `auto`

### 7. flex-flow

Shorthand property for `flex-direction` and `flex-wrap`.  
This property combines both the direction and wrapping behavior into a single declaration.

- **Example:** `flex-flow: row wrap;`
    - This arranges items in a row and allows them to wrap onto multiple lines.
- **Values:**
    - Combines values for `flex-direction` and `flex-wrap`.
    - **Default value:** `row nowrap`

### 8. justify-self

Aligns an individual flex item along the main axis.  
This property affects the alignment of a single item relative to its container's main axis.

- **Example:** `justify-self: center;`
    - This centers a single item within its flex container along the main axis.
- **Values:**
    - `auto`: Inherits the alignment from the parent container.
    - `flex-start`: Aligns the item at the start of the main axis.
    - `flex-end`: Aligns the item at the end of the main axis.
    - `center`: Centers the item along the main axis.
    - `baseline`: Aligns the item's baseline with the parent's baseline.
    - `stretch`: Stretches the item to fill the container.
    - **Default value:** `auto`
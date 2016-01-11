This page contains css classes that CleverStyle CMS consider as special, and may style, modify and add events handlers to elements with such classes.

### General purpose styling
* `cs-pointer`
* `cs-button`
* `cs-button-compact`
* `cs-left` `cs-center` `cs-right`
* `cs-left-even` `cs-center-even` `cs-right-even`
* `cs-left-odd` `cs-center-odd` `cs-right-odd`
* `cs-left-all` `cs-center-all` `cs-right-all`

#### cs-pointer
Adds style `cursor: pointer` to element, useful for clickable icons and other elements.

#### cs-left cs-center cs-right
These classes applies corresponding text alignment to element

#### cs-left-even cs-center-even cs-right-even
These classes applies `text-align : {side}; vertical-align : middle; padding : 2px;` to every even cell of every row in `table`.

#### cs-left-odd cs-center-odd cs-right-odd
Similar to previous, but for odd cells.

#### cs-left-all cs-center-all cs-right-all
Combination of 2 previous.
In additional regardless element tag applies `text-align : {side} !important;` style.


*h* class is used for HTML generation (mostly) in accordance with the standards of HTML5 (and/or XHTML), and with useful syntax extensions for simpler usage.

### [Methods](#methods) [Tags rendering](#tags-rendering) [Special processing](#special-processing)

<a id="methods" />
###[Up](#wrapper) Methods

h class has several general-purpose methods besides other "magic":
* url
* level

#### string url($url : string, $absolute = false : bool)
Adds, if necessary, slash or domain at the beginning of the url, provides correct absolute/relative url

#### string level($in : string, $level = 1 : int)
Line padding for a structured source code (adds tabs)

<a id="tags-rendering" />
###[Up](#wrapper) Tags rendering

Tags generation is done with the help of simplest CSS selectors and inexistent methods (magic with *__callStatic()*).

Let's consider how it works on examples.

#### Simplest:

	h::div('Content')
results

	<div>
		Content
	</div>

#### With class:

	h::{'h1.cs-center'}('Content')
results

	<h1 class="cs-center">
		Content
	</h1>

#### Even with several classes:

	h::{'p.cs-center.more'}('Content')
results

	<p class="cs-center more">
		Content
	</p>

#### Attributes and id are also supported:

	h::{'td#cell[colspan=2]'}('Content')
results

	<td id="cell" colspan="2">
		Content
	</td>

#### Some attributes does not require value:

	h::{'input#id[required]'}()
results

	<input id="id" required>

#### If id, classes and attributes are used together (in any combination) - order *tag/id/classes/attributes* is important:

	h::{'td#cell.table-cell.red[colspan=2][rowspan=3]'}('Content')
results

	<td id="cell" class="table-cell red" colspan="2" rowspan="3">
		Content
	</td>

#### Other attributes may be specified as well:

	h::{'h1.main-title'}(
		'Heading',
		[
			'title'	=> 'Some heading title'
		]
	)
results

	<h1 class="main-title" title="Some heading title">
		Heading
	</h1>

#### And, of course, it is possible to render chained tags at once:

	h::{'tr td'}('Content')
results

	<tr>
		<td>
			Content
		</td>
	</tr>

#### For many cases it is useful to work with arrays:

	h::{'tr td'}([
		'First cell',
		'Second cell',
		'Third cell'
	])
results

	<tr>
		<td>
			First cell
		</td>
		<td>
			Second cell
		</td>
		<td>
			Third cell
		</td>
	</tr>
If array specified - latest tag will be generated for every element of array.

#### Naturally, if you do not get this list from somewhere, but write it from the beginning - you can write it without square braces:

	h::{'tr td'}(
		'First cell',
		'Second cell',
		'Third cell'
	)
results

	<tr>
		<td>
			First cell
		</td>
		<td>
			Second cell
		</td>
		<td>
			Third cell
		</td>
	</tr>

#### Again, naturally, elements may be not strings, but arrays (as it may be specified for one tag without array, recall additional attributes):

	h::{'tr.row td.cs-left[style=text-align:left;][colspan=2]'}(
		'First cell',
		[
			'Second cell',
			[
				'class'		=> 'middle-cell',
				'style'		=> 'color:red;',
				'colspan'	=> 1
			]
		],
		[
			'Third cell',
			[
				'colspan'	=> false
			]
		]
	)
results

	<tr class="row">
		<td class="cs-left" colspan="2" style="text-align:left;">
			First cell
		</td>
		<td class="cs-left middle-cell" colspan="1" style="text-align:left;color:red;">
			Second cell
		</td>
		<td class="cs-left" style="text-align:left;">
			Third cell
		</td>
	</tr>
There are several notices here:
* classes are joined together
* styles are also joined together, so, it is recommended do not emit trailing semicolon
* other attributes will be just replaced
* if attribute is set to boolean *false* - attribute will bot be rendered (string false, or just empty value will work fine)

#### One more trick (beyond CSS specification) is shifting of element for array iteration:

	h::{'tr| td'}([
		'First cell',
		'Second cell',
		'Third cell'
	])
results

	<tr>
		<td>
			First cell
		</td>
	<tr>
	</tr>
		<td>
			Second cell
		</td>
	<tr>
	</tr>
		<td>
			Third cell
		</td>
	</tr>
As you can see, pipe symbol *|* forces to generate new cells, rows, not columns. Such method does not allow to omit square braces. Other rules are the same.

#### Continuation of previous example - multidimensional array:

	h::{'tr| td'}([
		[
			'First row, first column',
			'First row, second column'
		],
		[
			'Second row, first column',
			'Second row, second column'
		]
	])
results

	<tr>
		<td>
			First row, first column
		</td>
		<td>
			First row, second column
		</td>
	<tr>
	<tr>
		<td>
			Second row, first column
		</td>
		<td>
			Second row, second column
		</td>
	<tr>

#### It is possible to render several elements from group with common attributes:

	h::{'tr| td'}([
		[
			'First row, first column',
			'First row, second column'
		],
		[
			[
				'Second row',
				'Third row'
			],
			[
				'class'	=> 'cs-right'
			]
		]
	])
results

	<tr>
		<td>
			First row, first column
		</td>
		<td>
			First row, second column
		</td>
	<tr>
	<tr>
		<td class="cs-right">
			Second row, first column
		</td class="cs-right">
		<td>
			Second row, second column
		</td>
	<tr>

<a id="special-processing" />
###[Up](#wrapper) Special processing

Some tags have special syntax features, that extends general rules described before, they are:
* br
* button
* datalist/select
* form
* img
* input
* style
* textarea

#### br
Does not follow general rules, accept as parameter only number (default 1) - how much times br tag should be rendered:

	h::br()
results

	<br>
This tag is unpaired, so, no close tag.

	h::br(3)
results

	<br><br><br>

#### button
Works by general rules, but if *type* attribute is not specified - it will be automatically set to *button*.

#### datalist/select
These tags have a little bit extended syntax. First parameter may be not a string, but array.

##### If array is indexed - elements of array will be generated as *option* tags (so, for rendering of several datalist/select tags with array it is necessary to take first parameter as array of array):

	h::select(
		[
			'first',
			'second'
		],
		[
			'selected' => 'second'
		]
	)
results

	<select>
		<option value="first">
			first
		</option>
		<option selected value="second">
			second
		</option>
	</select>
Also, here is used *selected* attribute, it is rendered as single, but specified with value (string, or even array). If value of arbitrary *option* tag is equal to *selected* value, this attribute will be added (if attribute is not specified - *selected* will be added to the first *option* tag).

##### There is a little bit extended form, when value of *option* tag should be different from inner content:

	h::select(
		[
			'in'	=> [
				'first',
				'second'
			],
			'value'	=> [
				'value1',
				'value2'
			]
		],
		[
			'selected' => 'value2'
		]
	)
results

	<select>
		<option value="value1">
			first
		</option>
		<option selected value="value2">
			second
		</option>
	</select>

#### form
Works by general rules, but if *method* attribute is not specified - it will be automatically set to *post*, and if *method* is set to *post* - *input[type=hidden][name=session]* with value of current user session id will be added automatically (as it is needed by security system of CleverStyle CMS).

#### img
Works by general rules, but if *alt* attribute is not specified - it will be automatically set to empty string.

#### input
Works by general rules, but:
* accepts only one parameter
* if *type* attribute is not specified - it will be automatically set to *text*
* behaves differently for different values of *type* attribute

##### Example of simplest input:

	h::{'input[name=login]'}()
results

	<input name="login">
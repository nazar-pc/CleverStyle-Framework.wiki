*h* class is used for HTML generation (mostly) in accordance with the standards of HTML5 (and/or XHTML), and with useful syntax extensions for simpler usage.

### [Methods](#methods) [Tags rendering](#tags_rendering)

<a id="methods" />
###[Up](#up) Methods

h class has several general-purpose methods besides other "magic":
* url
* level

#### string url($url : string, $absolute = false : bool)
Adds, if necessary, slash or domain at the beginning of the url, provides correct absolute/relative url

#### string level($in : string, $level = 1 : int)
Line padding for a structured source code (adds tabs)

<a id="tags_rendering" />
###[Up](#up) Tags rendering

Tags generation is done with the help of simplest CSS selectors and inexistent methods (magic with *__callStatic()*).

Let's consider how it works on examples.

##### Simplest:

	h::div('Content')
results

	<div>
		Content
	</div>
##### With class:

	h::{'h1.cs-center'}('Content')
results

	<h1 class="cs-center">
		Content
	</h1>
##### Even with several classes:

	h::{'p.cs-center.more'}('Content')
results

	<p class="cs-center more">
		Content
	</p>
##### Attributes and id are also supported:

	h::{'td#cell[colspan=2]'}('Content')
results

	<td id="cell" colspan="2">
		Content
	</td>

##### If id, classes and attributes are used together (in any combination) - order *tag/id/classes/attributes* is important:

	h::{'td#cell.table-cell.red[colspan=2][rowspan=3]'}('Content')
results

	<td id="cell" class="table-cell red" colspan="2" rowspan="3">
		Content
	</td>

##### Other attributes may be specified as well:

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

##### And, of course, it is possible to render chained tags at once:

	h::{'tr td'}('Content')
results

	<tr>
		<td>
			Content
		</td>
	</tr>
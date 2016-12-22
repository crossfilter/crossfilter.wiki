# Crossfilter Gotchas

Work in Progress - come back soon!

This wiki expands on some of the precise but very terse definitions in the [API Reference](API-Reference). The goal is to provide more context, explanation, and examples for those definitions.

This wiki may not be as precise as the API Reference. If there are any contradictions, the API Reference is probably correct! It has been studied and discussed for many years, whereas this wiki is a new effort to gather explanations given in user groups and Stack Overflow. Also, since this is more verbose, there is more to get wrong.

### Natural ordering of dimension and group values

### Consistent dimension and group value functions

The [API documentation for dimension.group()](https://github.com/crossfilter/crossfilter/wiki/API-Reference#dimension_group) states:

> Like the value function, *groupValue* must return a naturally-ordered value; furthermore, this order must be consistent with the dimension's value function!

Let's see why that is, and what kinds of group value functions are forbidden.

Inside, crossfilter will create an index with all rows of data ordered by the dimension value function...

Examples:

 * [SO: Strange behaviour for crossfilter function](http://stackoverflow.com/questions/39455989/strange-behaviour-for-crossfilter-group-function)

### A group does not observe its dimension's filters

Exceptions:
 * Since [crossfilter.groupAll()](https://github.com/crossfilter/crossfilter/wiki/API-Reference#crossfilter_groupAll) has no associated dimension, it observes all filters on all dimensions.
 * [dimension.top() and dimension.bottom()](https://github.com/crossfilter/crossfilter/wiki/API-Reference#dimension_top) observe all filters, including the current dimension's filters.

### `filterRange` does not include the top point

[`dimension.filterRange`](https://github.com/crossfilter/crossfilter/wiki/API-Reference#dimension_filterRange) does something you might not expect from a UI perspective:

> Filters records such that this dimension's value is greater than or equal to *range[0]*, and less than *range[1]*

When brushing with a mouselike interface, you probably expect the top of the brush to be inclusive, `range[0] <= x <= range[1]`, but instead it's `range[0] <= x < range[1]`. For example [dc-js/dc.js#568](https://github.com/dc-js/dc.js/issues/568) and [dc-js/dc.js#1066](https://github.com/dc-js/dc.js/issues/1066) complain about this. Crossfilter probably chose the definition that is nicest from a math and computer science perspective - it has good properties like `[1,2)` not overlapping with `[2,3)`. If you're using d3, adding a small percentage to the right/top domains of your scales is a good workaround.
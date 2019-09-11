# Crossfilter Gotchas

This wiki expands on some of the precise but terse definitions in the [API Reference](API-Reference). The goal is to provide more context, explanation, and examples for those definitions.

If there are any contradictions between this page and the API Reference, the API Reference is probably correct. It has been studied and discussed for many years, whereas this wiki is a new effort to gather explanations given in user groups and Stack Overflow.

### Natural ordering of dimension and group values

[crossfilter.dimension](https://github.com/crossfilter/crossfilter/wiki/API-Reference#dimension) specifies:

> **The function must return naturally-ordered values**, *i.e.*, values that behave correctly with respect to JavaScript's `<`, `<=`, `>=` and `>` operators.

In particular, this means that your dimension and group value functions must never return `NaN`, `undefined`, or `null`. 

 * All comparison operators return false for `NaN`, so it is impossible to sort
 * `undefined` will coerce to `NaN` if it is compared to a number, and will also return false whenever compared with a string
 * `null` does actually compare correctly with numbers (it coerces to zero), but it returns false whenever compared with a string

This frequently comes up when defining a dimension key function which accesses a field of the row, but the field is not always there:

```js
var cf = crossfilter([{a: 1, b: 2}, {b: 1, c: 3}, {a: 0, b: 2, c: 4}]);
var dimA = cf.dimension(function(d) { return d.a; }); // will return undefined for row 2
```

Make sure it has a default value!

```js
var dimA = cf.dimension(function(d) { return d.a || 0; });
```

You also must not mix string and number data, because when the strings are coerced to numbers in order to perform comparison, they will also become `NaN` (unless they contain valid representations of numbers).

Likewise, you must not mix array and number values. Array keys are coerced to strings. You probably don't want to mix array and string values either, but at least the behavior is well-defined.

The defined behavior makes sense, but the gotcha is that crossfilter will not tell you if your data has problems. It would be extremely inefficient to check for bad values with every comparison. So instead, you will just see weird results that don't make sense. Or you'll even get a stack overflow! [Maximum call stack size exceeded](https://github.com/square/crossfilter/issues/27).

Even one bad value can corrupt the entire index - for example, I spent hours debugging a situation where the keys looked like `abc.1`, `abc.2`, `abc.3`, ... `abc.59`. `abc.3` was missing, `abc.19` mapped to `abc.5`, and the rest of `abc.1*` were missing. Bad sorting of mixed alphanumeric values? No, the root cause was that one other key was `undefined`.

Another corollary is that every control flow path in the value function must return a value. A common mistake is to think that rows will be excluded if they do not match any of the conditions:

```js
var dim = cf.dimension(function(d) {
    if(d.x === 'option1')
        return 1;
    else if(d.x === 'option2')
        return 2;
    else if(d.x === 'option3')
        return 3;
});
```
But what happens if `d.x` does not match any of these conditions? If the control flow "falls off the end" a JavaScript function will return `undefined`, but the rows will still be included, leading to all the badness described above. 

Make sure that your value function always returns a value:
```js
var dim = cf.dimension(function(d) {
    if(d.x === 'option1')
        return 1;
    else if(d.x === 'option2')
        return 2;
    else if(d.x === 'option3')
        return 3;
    return 0;
});
```
If you need to exclude those values, you'll need to [use a fake group for that](https://github.com/dc-js/dc.js/wiki/FAQ#remove-particular-bins), since crossfilter dimensions & groups always account for all rows, except for what's filtered. Applying the fake group to the example above, you could remove the invalid `0` case with 
```js
group2 = remove_bins(group, 0);
```

### Consistent dimension and group value functions

The [API documentation for dimension.group()](https://github.com/crossfilter/crossfilter/wiki/API-Reference#dimension_group) states:

> Like the value function, *groupValue* must return a naturally-ordered value; furthermore, this order must be consistent with the dimension's value function!

This means that if you were to sort all the records by the group value function, you should get the same result as if you sorted them by the dimension value function.

Examples:

 * If your dimension key is dates, you can't use `d.getMonth()` as your group key, at least not if your data spans more than one year. This would result in disjoint segments of the dimension-sorted index mapping to a single group bin.

 * The group key function can't reverse the order of the dimension group key. [SO: Strange behaviour for crossfilter function](http://stackoverflow.com/questions/39455989/strange-behaviour-for-crossfilter-group-function)

Internally, crossfilter will create an index in each dimension ordering all rows of data ordered by the dimension value function. When constructing the group or adding new data, crossfilter will iterate through the rows in dimension order, adding a contiguous segment of rows to the current bin. If the rows that belong in a bin are not contiguous, not all of them will get added. If the ordering for the group key is not the same as the dimension key, it won't find the correct segments.


### A group does not observe its dimension's filters

[dimension.group()](https://github.com/crossfilter/crossfilter/wiki/API-Reference#dimension_group) states:

> a grouping intersects the crossfilter's current filters, **except for the associated dimension's filter**. Thus, group methods consider only records that satisfy every filter except this dimension's filter. So, if the crossfilter of payments is filtered by type and total, then group by total only observes the filter by type.

At first glance, this might seem like a weird special case, but this is usually what you want for drawing charts with crossfilter. Each chart will pull its data from a crossfilter group, and when a brush or selection event happens, it will filter the data through its dimension. But you usually do not want the chart to change itself when brushing - for example, you want a bar chart to grey out some bars to show they are not included, without hiding them or changing their height.

A consequence of this behavior is that you probably want a unique dimension for each chart, and you probably want the group for a chart to correspond to its dimension. This way, brushing or making a selection in any chart will reflect in all the other charts, but won't affect the chart where the selection was made.

One exception is when multiple charts display and/or filter the same dimension, for example in dc.js [range/focus charts](http://dc-js.github.io/dc.js/docs/html/dc.coordinateGridMixin.html#rangeChart__anchor) where one chart zooms to the range selected in another chart. Although you typically want other charts to reflect this selection, if the range chart were affected by the focus chart, you'd see it droop to zero outside of the filtered area. This pattern can be extended to multiple charts all displaying or manipulating the same filter.

It's useful to know that other functions do not follow the same pattern:
 * Since [crossfilter.groupAll()](https://github.com/crossfilter/crossfilter/wiki/API-Reference#crossfilter_groupAll) has no associated dimension, it observes all filters on all dimensions. ([dimension.groupAll()](https://github.com/crossfilter/crossfilter/wiki/API-Reference#dimension_groupAll) does not observe filters on the current dimension.)
 * [dimension.top() and dimension.bottom()](https://github.com/crossfilter/crossfilter/wiki/API-Reference#dimension_top) observe all filters, _including_ the current dimension's filters. This makes these functions useful for displaying data tables.

### Bins of value zero are still included

Or: group bins still exist after filtering.

Any groups will have bins (key/value pairs) for any values which are zero because of the filters. This is, if a key is produced by the dimension key and group key functions for any row, `group.all()` will produce a key/value pair for it, even if the value is zero.

The results can be surprising if the chart naively draws all key/value pairs, (as dc.js does). For example, space will be reserved for a bar in a bar or row chart, but nothing will be drawn in that spot because the value is zero.

The result is the same whether data or filters are added first. For consistency, when data is added to a crossfilter, bins are added and `reduceAdd` is called for all rows and their corresponding bins. Afterward, `reduceRemove` is called for any row/bin which does not match one of the filters.

If you want zero values not to be displayed, one way to achieve this is to create [a fake group which removes those bins](https://github.com/dc-js/dc.js/wiki/FAQ#remove-empty-bins). This wraps the group in another object which supports `group.all()` and filters the data as it is requested. Thus bins will be removed and added as their values become zero or non-zero.


### `filterRange` does not include the top point

[`dimension.filterRange`](https://github.com/crossfilter/crossfilter/wiki/API-Reference#dimension_filterRange) does something you might not expect from a UI perspective:

> Filters records such that this dimension's value is greater than or equal to *range[0]*, and less than *range[1]*

When brushing with a mouselike interface, you probably expect the top of the brush to be inclusive, `range[0] <= x <= range[1]`, but instead it's `range[0] <= x < range[1]`. For example [dc-js/dc.js#568](https://github.com/dc-js/dc.js/issues/568) and [dc-js/dc.js#1066](https://github.com/dc-js/dc.js/issues/1066) complain about this. Crossfilter probably chose the definition that is nicest from a math and computer science perspective - it has good properties like `[1,2)` not overlapping with `[2,3)`. If you're using d3, adding a small percentage to the right/top domains of your scales is a good workaround.

### Dimension filters don't return the current values

Unlike JavaScript's `array.filter()` function, a dimension's `filter` functions (`.filter()`, `.filterExact()`, `.filterRange()`, `.filterFunction()`, and `.filterAll()`) do not return the matching records. Instead, they modify the current state of the crossfilter imperatively, and return the dimension for function chaining.

### group.all() returns a direct reference to the internal group array

Do not modify the returned array from group.all() - specifically, do not apply .sort() to it directly. This re-orders the internal group array and filters will start giving incorrect results.

Instead either:

 * use group.top() etc which return a (copied) sorted version of the group
 * apply .filter() to the result (eg: group.all().filter().sort()) which creates a new array before sorting
 * use the .slice() method with no arguments to create a new copy before sorting, eg group.all().slice().sort()

### Group values may creep during filtering, usually due to limited floating point precision

For efficiency, group values are incrementally updated in place with the add and remove reducers. Brushing will result in the removal and re-addition of some of the same values. Certain operations, eg. addition in math are commutative and associative, but on a physical computer, they are generally not. Subtracting and adding floating point numbers in various orders as done when crossfiltering will not yield identical results; depending on the magnitude of the numbers, some difference may arise. This difference can cause trouble, even if small, eg. 10E-100, if the user code expects an exact zero (eg. to not render a group if none of its elements are currently selected) so with floating point numbers, the check should be for an absolute value of greater than some epsilon. The differences can be greater if the order of magnitude of the FP numbers varies wildly. 

Small integers are commutative and associative with respect to addition on the CPU, so another possibility is to map the original values to integers (eg. represent cents instead of euros/dollars). Very large integers are not immune to the limited precision of the CPU though. The [largest safe integer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER) is a constraint not just for individual values but for the aggregations and any interim aggregations. 

Yet another approach is to make a new crossfilter object every once in a while, eg. during user inactivity.

### Reduced efficiency of `filterFunction`

The `filterFunction` is an appealing [option](https://github.com/crossfilter/crossfilter/wiki/API-Reference#dimension_filterFunction) when the selection is not a specific value or range. But unlike these, `filterFunction` is slower for two reasons, compounding the effect of each other: 

1. it evaluates the function, which is, unlike with the dimension value, isn't precomputed, indexed, sorted etc.
2. it performs a full table scan doing so, whereas an exact or range filter just loops through those rows where the selection status changed from selected to not selected or the other way around - it knows the indices due to having a mapping between sorted values and original data array indices

### Reducer functions

Associative, commutative functions with an inverse, eg. sum, product or count are easy enough. For averages, the sum and the count both need to be aggregated, and the final group values divided. Generally, for things like average, variance or standard deviation, an [online algorithm](https://en.wikipedia.org/wiki/Online_algorithm) is needed, such as [this sd algo](https://www.johndcook.com/blog/standard_deviation/). Online algorithms will probably involve multiple aggregate properties per group, on whose basis the final aggregate can be calculated. Numerical stability with respect to the expected dataset(s) is a significant consideration, especially due to the likelihood of the same samples going in and out of grouping buckets repeatedly.

For something seemingly as simple as min or max, used for example for axis scale domains of trellised plots, some specific data structure may be needed for efficiency - in the case of min/max, the [priority queue](https://en.wikipedia.org/wiki/Priority_queue) eg. implemented as a [heap](https://en.wikipedia.org/wiki/Heap_(data_structure)).

The [crossfilter/reductio](https://github.com/crossfilter/reductio) repository is a great place to find solutions for common needs.
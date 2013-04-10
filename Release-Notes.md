Patch versions always include various bug fixes; see the full compare for details. For major and minor versions, new features are listed below.

## 1.2.0 - April 10, 2013

* Add [dimension.remove()](API-Reference#wiki-dimension_remove) for removing a dimension.
* Add [group.remove()](API-Reference#wiki-group_remove) for removing a group.
* Add [dimension.filterFunction(…)](API-Reference#wiki-dimension_filterFunction) for filtering by arbitrary functions.

**Important:** in patch versions v1.1.1-v1.1.3, attempts were made to support incomparable dimension values, such as `NaN` and `undefined`. This patch has been reverted; your dimension **must** return naturally-ordered values as [stated in the documentation](API-Reference#wiki-dimension).

## 1.1.0 - September 16, 2012

* Add [dimension.bottom(k)](API-Reference#wiki-dimension_bottom).

## 1.0.0 - March 16, 2012

* First public release.
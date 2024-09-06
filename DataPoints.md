When we want to input some data we have to do that in the form of a `DataPoint` object. Why is this? Well, since ChartJS allows data to be either generics (strings, numbers, booleans) as well as objects like ones that represent coordinates, we needed a good way to translate that.

This is just a generic data point, this can be a string, boolean or a numeric value.
```java
DataPoint[] genericDataPoints = DataPointHelper.dataPoints(new Integer[]{50, 20, 60});
```

```java
```
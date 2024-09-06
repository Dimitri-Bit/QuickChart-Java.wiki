When we want to input some data we have to do that in the form of a `DataPoint` object. Why is this? Well, since ChartJS allows data to be either generics (strings, numbers, booleans) as well as objects like ones that represent coordinates, we needed a good way to translate that.

This is just a generic data point, this can be a string, boolean or a numeric value.
```java
DataPoint[] genericDataPoints = DataPointHelper.dataPoints(new Integer[]{50, 20, 60});
```

This is a location & radius data point. It can be used in a scatter/bubble chart like [this one](https://quickchart.io/documentation/chart-types/#bubble-chart)
```java
LocationDataPoint location1 = LocationDataPoint.builder()
    .x(5)
    .y(2)
    .r(2)
    .build();

LocationDataPoint location2 = LocationDataPoint.builder()
    .x(5)
    .y(2)
    .r(2)
    .build();

DataPoint[] locationDataPoints = new DataPoint[]{location1, location2};
```

This is a sankeys data point, like [this one](https://quickchart.io/documentation/chart-types/#sankeys)
```java
SankeyDataPoint sankey1 = SankeyDataPoint.builder()
        .from("Step A")
        .to("Step B")
        .flow(10)
        .build();

DataPoint[] sankeyDataPoint = new DataPoint[]{sankey1};
```

These are the currently available data points, if these do not fit your needs you can create your own one. Simply create a class and implement the `DataPoint` interface, from there add any properties you need. You can find a short guide [here](https://github.com/Dimitri-Bit/QuickChart-Java/wiki/Creating-Your-Own-Properties)
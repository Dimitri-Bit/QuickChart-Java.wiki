Lets create a simple chart and go over each step in depth.

```java
public class Main {
    public static void main(String[] args) {
        ChartDataSet dogsDataSet = ChartDataSetImpl.builder()
                .data(DataPointHelper.dataPoints(new Integer[]{50, 60, 70, 180, 190}))
                .build();

        ChartDataSet catsDataSet = ChartDataSetImpl.builder()
                .data(DataPointHelper.dataPoints(new Integer[]{100, 200, 300, 400, 500}))
                .build();

        ChartData data = ChartDataImpl.builder()
                .labels(new String[]{"January", "February", "March", "April", "May"})
                .datasets(new ChartDataSet[]{dogsDataSet, catsDataSet})
                .build();

        Chart chart = ChartImpl.builder()
                .type("radar")
                .data(data)
                .build();
    }
}
```
Here we are representing a radar chart, lets go and explain some things.

## Interfaces
The first thing you have probably noticed is that we are using interfaces and their implementations instead of objects directly. You can see the reasoning behind this [here](https://github.com/Dimitri-Bit/QuickChart-Java/wiki/Creating-Your-Own-Properties)

## Datasets

```java
ChartDataSet dogsDataSet = ChartDataSetImpl.builder()
    .data(DataPointHelper.dataPoints(new Integer[]{50, 60, 70, 180, 190}))
    .build();
```

When creating a chart dataset we're using the java [builder pattern](https://www.geeksforgeeks.org/builder-pattern-in-java/) to configure it.

The `.data()` method only accepts an array of `DataPoint` objects, but since we're using Integers we can use a helper method to convert them into DataPoints. The `DataPointHelper.dataPoints()` method accepts an array of generics.

Why does data need to be in a DataPoint object? Take a look at [DataPoints](https://github.com/Dimitri-Bit/QuickChart-Java/wiki/DataPoints)

## Data
After making our datasets we need to wrap it in a `Data` object.

```java
ChartData data = ChartDataImpl.builder()
    .labels(new String[]{"January", "February", "March", "April", "May"})
    .datasets(new ChartDataSet[]{dogsDataSet, catsDataSet})
    .build();
```
In the `Data` object we set the labels. These are just an array of strings.

## Chart
```java
Chart chart = ChartImpl.builder()
    .type("radar")
    .data(data)
    .build();
```
Finally we create the `Chart` object and throw the `Data` in there, here we also set the type of the chart.

## QuickChart
Now that we have configured our Chart lets actually do something with it.
```java
QuickChart quickChart = new QuickChart();
quickChart.setChart(chart);
```
We create a `QuickChart` object and set the Chart property.

Now we can call some methods:
```java
quickChart.toJson();
quickChart.getUrl();
```
- `toJson()` returns a string containing a valid JSON configuration of our chart which can be used with quickchart.
- `getUrl()` returns a valid quickchart url for our chart.

```java
try {
    quickChart.toFile("myPath");
} catch (IOException e) {
    throw new RuntimeException(e);
}
```
- `toFile(path)` saves your chart as a .jpg to your desired location.

```java
try {
    byte[] chartBytes = quickChart.postChart();
} catch (IOException e) {
    throw new RuntimeException(e);
}
```
- `postChart()` returns your chart in bytes.

The rest of the methods:
- `setWidth` sets the chart width
- `setHeight` sets the chart height
- `setDevicePixelRatio` Device pixel ratio of the output. Image width and height are multiplied by this value. Defaults to 2.0
- `setBackgroundColor` sets the background color
- `setVersion` sets the version
- `setHost` if you are self hosting and not using quickchart.io
- `setPath` defaults to the `/chart` path
- `schema` defaults to http
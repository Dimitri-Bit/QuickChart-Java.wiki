**Currently v3 and v4 options are not supported**

Lets take a look at options. Lets create a simple chart and disable some grid lines.
```java
public class Main {
    public static void main(String[] args) {

        // First let's create our options
        GridLinesOption gridLines = GridLinesOptionImpl.builder()
                .display(false)
                .build();

        AxesOption yAxes = AxesOptionImpl.builder()
                .gridLines(gridLines)
                .build();

        ScalesOption scales = ScalesOptionImpl.builder()
                .yAxes(new AxesOption[]{yAxes})
                .build();

        Options options = OptionsImpl.builder()
                .scales(scales)
                .build();

        // Now let's create our chart
        ChartDataSet dataSet = ChartDataSetImpl.builder()
                .data(DataPointHelper.dataPoints(new Integer[]{50, 60, 70, 180}))
                .label("Users")
                .build();

        ChartData data = ChartDataImpl.builder()
                .datasets(new ChartDataSet[]{dataSet})
                .labels(new String[]{"Q1", "Q2", "Q3", "Q4"})
                .build();

        Chart chart = ChartImpl.builder()
                .type("bar")
                .data(data)
                .options(options)
                .build();

        QuickChart quickChart = new QuickChart();
        quickChart.setChart(chart);
        
        // Check out our chart
        System.out.println(quickChart.getUrl());
    }
}
```

Note that when importing some options, in the package name, we see `v2`. For example `me.dimitri.model.options.v2.impl.OptionsImpl`. ChartJS is a bit different depending on what version you're using, for now we only support v2 but once support is added for other versions they will probably be differentiated by the package name.
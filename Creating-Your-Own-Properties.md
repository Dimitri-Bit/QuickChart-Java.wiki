QuickChart-Java uses loose coupling to add more flexibility, this allows us to change parts of the library for our own use seamlessly. Currently each interface has a implementation provided by the library, the implementations follow the same name of the interface with the `Impl` suffix. Now, why use loose coupling?

Lets say the current `ChartDataSetImpl` isn't quite up to your liking, perhaps its missing a lot of properties you need or you just flat out don't like it. You can create your own implementation and use it with the rest of the library without issue. Lets see how:

```java
import lombok.Getter;
import lombok.Setter;
import me.dimitri.model.chart.ChartDataSet;

@Getter
@Setter
public class CustomDataSetImpl implements ChartDataSet {

    private String backgroundColor;
    private String borderCapStyle;
    private String borderColor;

}
```
We are using Lombok in this example but it is not necessary.
We create our own `CustomDataSetImpl` and implement the `ChartDataSet` interface, after that we add some properties we want and we're done! Now you can use your custom dataset implementation without any issue.

This is especially useful when it comes to `Options` & `Plugins`.


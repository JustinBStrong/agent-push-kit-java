

# EventFilter

## oneOf schemas
* [FilterGroup](FilterGroup.md)
* [FilterNot](FilterNot.md)
* [TextFilterCondition](TextFilterCondition.md)
* [TimeFilterCondition](TimeFilterCondition.md)

## Example
```java
// Import classes:
import com.agentpushkit.client.model.EventFilter;
import com.agentpushkit.client.model.FilterGroup;
import com.agentpushkit.client.model.FilterNot;
import com.agentpushkit.client.model.TextFilterCondition;
import com.agentpushkit.client.model.TimeFilterCondition;

public class Example {
    public static void main(String[] args) {
        EventFilter exampleEventFilter = new EventFilter();

        // create a new FilterGroup
        FilterGroup exampleFilterGroup = new FilterGroup();
        // set EventFilter to FilterGroup
        exampleEventFilter.setActualInstance(exampleFilterGroup);
        // to get back the FilterGroup set earlier
        FilterGroup testFilterGroup = (FilterGroup) exampleEventFilter.getActualInstance();

        // create a new FilterNot
        FilterNot exampleFilterNot = new FilterNot();
        // set EventFilter to FilterNot
        exampleEventFilter.setActualInstance(exampleFilterNot);
        // to get back the FilterNot set earlier
        FilterNot testFilterNot = (FilterNot) exampleEventFilter.getActualInstance();

        // create a new TextFilterCondition
        TextFilterCondition exampleTextFilterCondition = new TextFilterCondition();
        // set EventFilter to TextFilterCondition
        exampleEventFilter.setActualInstance(exampleTextFilterCondition);
        // to get back the TextFilterCondition set earlier
        TextFilterCondition testTextFilterCondition = (TextFilterCondition) exampleEventFilter.getActualInstance();

        // create a new TimeFilterCondition
        TimeFilterCondition exampleTimeFilterCondition = new TimeFilterCondition();
        // set EventFilter to TimeFilterCondition
        exampleEventFilter.setActualInstance(exampleTimeFilterCondition);
        // to get back the TimeFilterCondition set earlier
        TimeFilterCondition testTimeFilterCondition = (TimeFilterCondition) exampleEventFilter.getActualInstance();
    }
}
```



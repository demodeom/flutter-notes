# Slider

Slider

<!-- more -->

## Slider

```
Slider(
            value: age,
            min: 0,
            max: 100,
            divisions: 4,
            label: "$age",
            onChanged: (value) {
              setState(() {
                age = value;
              });
            },
          ),
```



## RangeSlider

```
RangeSlider(
            values: selectedRange,
            min: 0,
            max: 100,
            divisions: 4,
            labels: RangeLabels("${selectedRange.start}", "${selectedRange.end}"),
            onChanged: (value) {
              setState(() {
                selectedRange = value;
              });
            },
          ),
```



## CupertinoSlider

An iOS-style slider.








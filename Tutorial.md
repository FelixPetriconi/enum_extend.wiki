## Range Based Loop Over All Enumerated Values
### Problem
~~~C++
enum Color class {
  Red = 0x4,
  Green = 0x8,
  Blue = 0x10
}
~~~

### Solution

Create a range that encapsulates a begin() and end().

~~~C++

for (auto c : enum_extend::range<Color>()) {
  // iterates over all values
}

~~~

## Context Related Loop Over A Subset Of Enumerated Values
### Problem

~~~C++
enum TrafficLightStates class {
  Red = 0x1,
  Yellow = 0x2,
  Green = 0x4,
  YellowRed = Red | Yelow
}
~~~

Some enumerated values are composed from others and we need to iterate over all those where a specific bit is set.

### Solution

Use the filtered_range and pass a predicate that specifies all valid states.

~~~C++
enum TrafficLightStates class {
  Red = 0x1,
  Yellow = 0x2,
  Green = 0x4,
  YellowRed = Red | Yelow
}

auto yellowStates = [](TrafficLightStates s) { 
  return (s & TrafficLightStates::Yellow) != 0;
}

for (auto state : enum_extend::FilteredRange<TrafficLightStates>(yellowStates)) {
  // iterates over Yellow and YellowRed
}
~~~

## Incrementing And Decrementing An Enumerated Value
### Problem
### Solution

## Getting A Textual Representation Of An Enumerated Value 
### Problem
### Solution

## Binding Several Decorations Onto A Single Enumerated Value
### Problem
### Solution

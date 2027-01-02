# Therma

[Open the temperature studio](https://madhavmycharla123.github.io/temperature-converter/)

Convert between Celsius, Fahrenheit, Kelvin and Rankine. Choose precision, swap scales, try a reference point or save a reading on this device. Expand Batch converter & CSV to convert up to 500 comma, space or newline-separated values.

## Run locally

Open index.html in a modern browser. The styles and logic are embedded in that file. The earlier external scripts and styles are unused. For a consistent storage origin, run python -m http.server 8000 and visit http://localhost:8000/.

## Check the results

| Mode | Input | Expected result |
| --- | --- | --- |
| Temperature | −40 °C | −40 °F |
| Temperature | 0 °C | 32 °F, 273.15 K, 491.67 °R |
| Temperature | 37 °C | 98.6 °F |
| Temperature | 100 °C | 212 °F |
| Temperature | −274 °C | Invalid |
| Difference | 10 °C | 18 °F |

Temperature uses the offset in °F = °C × 9/5 + 32. Difference converts changes in scale with no offset and permits negative changes. For a batch check, enter 0, 37, 100, -300 in Celsius temperature mode. Expect three valid rows and one invalid row.

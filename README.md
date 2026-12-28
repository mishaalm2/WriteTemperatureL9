# WriteTemperatureL9

Saves city temperatures to a binary file and reads them back. Practice with data streams in Java.

## Files

| File | What it does |
|---|---|
| [`WriteTemperature.java`](src/WriteTemperature.java) | Asks for city names and temperatures, then saves them with `DataOutputStream` |
| [`ReadTemperature.java`](src/ReadTemperature.java) | Reads the records with `DataInputStream` until the file ends |
| [`temperature.dat`](temperature.dat) | Sample data |

Each record is a city name (`writeUTF`) followed by a temperature (`writeDouble`). The reader must use the same order.

## How to run

From the main folder:

```
javac -d out src/*.java
java -cp out ReadTemperature
```

Output with the sample data:

```
The file is opened.

City 1
City name: Jeddah
Temperature: 34.0

City 2
City name: Taif
Temperature: 12.0

All city temperature records were read.
```

City names must be one word, because the program reads them with `Scanner.next()`.

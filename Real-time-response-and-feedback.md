
## Pins

Due to the c

## Filter

The HX711 sensor will often read rogue values that will return poor average values and cause problems with the drinks being 'ready' when there was a spiked value. Thus a small mean trim function was integrated to the ```HX711.cpp``` library to remove this in real time.

***
```c++
long HX711::read_trimmed_avg(int times) {
	std::vector<long> values(times);
	for (int i = 0; i < times; i++) {
		values[i] = read();
	}
	std::sort (values.begin(), values.end());
	std::vector<long>::const_iterator first =  values.begin() + 2;
	std::vector<long>::const_iterator last = values.end() - 2;
	std::vector<long> trimmed_mean(first, last);

	long sum = 0;

	for (auto& n : trimmed_mean)
		sum =+ n;
	return sum / trimmed_mean.size();
}

```
***

## I2C

## Multi-Threading vs Sequence

The following diagram displays the sequence of events; it is a completely sequential logic since it could be formulated as such. The response time is more than satsisfactory and making it parallel would only provide further complication. If it can be done in sequence then there is no reason to overcomplicate it.

### Sequence Diagram
<p align="center">
<img src="https://github.com/uog-mai/automated-bar/blob/develop/Software/assets/UMLDiagram.png">
</p>


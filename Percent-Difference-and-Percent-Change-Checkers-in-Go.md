## **Introduction**

go-difference-check is a Go package that provides functions to get the percent difference and percent change between two values.

## **Use cases**
The functions are essential for comparing two related values. Here are some scenarios as examples: 

**Percent Change**
- We can measure the percent change in the price of a specific stock over time. Firstly, we take the stock prices at two particular times. We subtract the later price from the earlier price. Then, we divide that difference by the earlier value. Finally, we multiply the result by 100. The resulting percent change is positive if the stock price has gone up and negative if the stock price has gone down. The formula is: 

  $\frac{newPrice - oldPrice}{oldPrice} \times 100$

- We can also measure software performance by tracking an endpoint's latency. Percent change is useful when we want to notice if there is a sudden spike or drop in latency. Firstly, we take the previous latency value and the current latency value. Then, we apply the formula below to calculate the percent change in latency. We can set a threshold for the calculated percent change. 

  $\frac{newValue - oldValue}{oldValue} \times 100$

**Percent difference**

- Percent difference is useful when we want to detect anomalies. We use the average value of two data points as a reference value. Firstly, we can get the average value by adding two values and dividing by 2. We subtract one value from another. Then, we divide that difference by the average value. Finally, we multiply the result by 100. We will ignore the minus sign in front of negative values because we are not referencing either value, so the resulting value is not an increment or decrement. The formula is: 

  $\left|\frac{newValue-oldValue}{averageValue}\right| \times 100$   


## **Package Installation**
### **Download package**
All projects created with the Go programming language can use the functions provided by this package for development purposes.
Run `go get github.com/sydneyshile/go-difference-check` to download the package for your Go project. Add the package name to the import list of your program. 

### **Command Line Interface tool**
We have built a command line application to use the functions. Please refer to https://github.com/automoto/diff-check repository for installation and usage guide.  

## **Demo**
We use the command line application to calculate percent change and percent difference. The image below shows the usage of the command line application to calculate percent change:

![Screenshot 2024-08-28 12 18 47 PM](https://github.com/user-attachments/assets/90773c88-f2aa-4c3d-8343-e826ed091336)

- For the first argument, we use the `-1` or `-first` flag followed by the first number to compare. 

- For the second argument, we use the `-2` or `-second` flag followed by the second number to compare.

- We can specify precision with the `-dp` or `-decimal-places` flag followed by a number ranging from 0 to 4. Any precision that is outside the range is not supported. If not specified, the default precision is 2. 

- The default calculation type is the percent difference. To calculate percent change, we use the `-t` or `-type` flag followed by `change`.

The image below shows the usage of the command line application to calculate the percent difference:
  
![Screenshot 2024-08-28 12 50 53 PM](https://github.com/user-attachments/assets/519cd654-cdc6-4c50-9e9d-759a38177397)






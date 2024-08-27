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

- Percent difference is useful when we want to detect anomaly, such as laptops. We use the average prices of two laptops as a reference value. We can get the average price by adding two prices and dividing by 2. Firstly, we subtract one price from another. Then, we divide that difference by the average value. Finally, we multiply the result by 100. We will ignore the minus sign in front of negative values because we are not referencing either price, so the price has not increased or decreased. The formula is: 

  $\left|\frac{newValue-oldValue}{averageValue}\right| \times 100$   

## **How to use this package**
### **Download package**
All projects created with the Go programming language can use the functions provided by this package for development purposes.
Run `go get github.com/sydneyshile/go-difference-check` to download the package for your Go project. Add the package name to the import list of your program. 

### **Command Line Interface tool**
There exists a command line application for accessing the functions. Please refer to https://github.com/automoto/diff-check repository for installation and usage guide.  

Demo






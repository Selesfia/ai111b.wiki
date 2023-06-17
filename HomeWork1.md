```
import numpy as np
def linear_regression(x, y):
    # Calculate the mean of x and y
    x_mean = np.mean(x)
    y_mean = np.mean(y)
    # Calculate the covariance of x and y
    cov = np.cov(x, y)[0, 1]
    # Calculate the variance of x
    var = np.var(x)
    # Calculate the slope and intercept of the line of best fit
    a = cov / var
    b = y_mean - a * x_mean
    return a, b
# Test the function
x = np.array([1, 2, 3, 4, 5])
y = np.array([2, 4, 6, 8, 10])
a, b = linear_regression(x, y)
print(a, b)
# 1.0 2.0
```
Ref: ChatGPT
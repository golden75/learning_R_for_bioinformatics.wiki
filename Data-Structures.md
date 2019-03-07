# Data Structures 

## Data frames  

Each column can be thought as a variable, and each row as a feature or an observation.  

In terms of R, each column is a *vector*. As in a vector, within each value will hold same type of data, and different columns can have different types.  

### Constructing a data.frame  

```R
a <- 1:5
b <- -3:1
c <- c("Hackberry Emperor","California tortoiseshell","Mourning cloak","Blue morpho","Painted lady")
df <- data.frame(a, b, c)
df
``` 

It will result in:
```R
   a  b                        c
 1 1 -3        Hackberry Emperor
 2 2 -2 California tortoiseshell
 3 3 -1           Mourning cloak
 4 4  0              Blue morpho
 5 5  1             Painted lady
```

Also we can assign names for these variables:  
```R
df <- data.frame(number = a, citations = b, family = c)
df
``` 


resulting;  
```
  number citations                   family
1      1        -3        Hackberry Emperor
2      2        -2 California tortoiseshell
3      3        -1           Mourning cloak
4      4         0              Blue morpho
5      5         1             Painted lady 
```   




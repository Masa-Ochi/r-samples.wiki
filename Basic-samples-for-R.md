# Normalization
### var: 1, mean: 0
`scale(x, center = min(x), scale = max(x)-min(x))`
### btw 0-1
`scale(x, center = min(x), scale = max(x)-min(x))`

# Visualization
### Template
> ```
> ggplot(data = <DATA>) + 
>   <GEOM_FUNCTION>( 
>     mapping = aes(<MAPPINGS>), 
>     stat = <STAT>, 
>     position = <POSITION> 
>   ) + 
>   <COORDINATE_FUNCTION> + 
>   <FACET_FUNCTION>
> ```

### Plot
* `ggplot( data = < DATA >) + < GEOM_FUNCTION >( mapping = aes( < MAPPINGS >))`
* `ggplot( data = mpg) + geom_point( mapping = aes( x = displ, y = hwy, color = class))`
* `ggplot( data = mpg) + geom_point( mapping = aes( x = displ, y = hwy, size = class))`
* `ggplot( data = mpg) + geom_point( mapping = aes( x = displ, y = hwy, alpha = class))`
* `ggplot( data = mpg) + geom_point( mapping = aes( x = displ, y = hwy, shape = class))`
* `ggplot( data = mpg) + geom_point( mapping = aes( x = displ, y = hwy), color = "blue")`

### Facet
* `ggplot( data = mpg) + geom_point( mapping = aes( x = displ, y = hwy)) + facet_wrap( ~ class, nrow = 2)`
* `ggplot( data = mpg) + geom_point( mapping = aes( x = displ, y = hwy)) + facet_grid( .~ class)`
* `ggplot( data = mpg) + geom_point( mapping = aes( x = displ, y = hwy)) + facet_grid( drv ~ cyl)`

### Smooth
* `ggplot( data = mpg) + geom_smooth( mapping = aes( x = displ, y = hwy, linetype = drv))`
* `ggplot( data = mpg, mapping = aes( x = displ, y = hwy)) + geom_point( mapping = aes( color = class)) + geom_smooth()`

### Bar chart
* `ggplot( data = diamonds) + geom_bar( mapping = aes( x = cut))`
* `ggplot( data = demo) + geom_bar( mapping = aes( x = a, y = b), stat = "identity" )`
* `ggplot( data = diamonds) + geom_bar( mapping = aes( x = cut, y = ..prop.., group = 1) )`
* `ggplot( data = diamonds) + stat_summary( mapping = aes( x = cut, y = depth), fun.ymin = min, fun.ymax = max, fun.y = median )`
* `ggplot( data = diamonds) + geom_bar( mapping = aes( x = cut, color = cut))`
* `ggplot( data = diamonds) + geom_bar( mapping = aes( x = cut, fill = clarity))`
* `ggplot( data = diamonds) + geom_bar( mapping = aes( x = cut, fill = clarity), position = "dodge" )`
* `ggplot( data = diamonds) + geom_bar( mapping = aes( x = cut, fill = clarity), position = "fill" )`
* `ggplot( data = mpg) + geom_point( mapping = aes( x = displ, y = hwy), position = "jitter" )`

### Coord flip
* `ggplot( data = mpg, mapping = aes( x = class, y = hwy)) + geom_boxplot()`
* `ggplot( data = mpg, mapping = aes( x = class, y = hwy)) + geom_boxplot() + coord_flip()`
> ```
> bar <- ggplot( data = diamonds) + geom_bar( mapping = aes( x = cut, fill = cut), show.legend = FALSE, width = 1 ) + theme( aspect.ratio = 1) + labs( x = NULL, y = NULL) 
> bar + coord_flip() 
> bar + coord_polar()
> ```

# Data transformation
### Setup
> ```
> library(nycflights13)
> library(tidyverse)
> ```



# Basic functions
* `seq(1, 10, length.out = 5)`
* `filter(mpg, year==1999 & cyl==4)`
* `View(nycflights13:: flights)`


# Tips
### To see shortcuts
> Alt-Shift-K
### To check R version
> ```
> install.packages("rversions")
> sessionInfo()
> ```
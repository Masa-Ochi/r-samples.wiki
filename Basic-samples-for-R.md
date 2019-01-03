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

### Freqpoly
* `ggplot(data=diamonds) + geom_freqpoly(mapping = aes( x = carat, color = cut), binwidth = 0.1)`

### Coord flip
* `ggplot( data = mpg, mapping = aes( x = class, y = hwy)) + geom_boxplot()`
* `ggplot( data = mpg, mapping = aes( x = class, y = hwy)) + geom_boxplot() + coord_flip()`
> ```
> bar <- ggplot( data = diamonds) + geom_bar( mapping = aes( x = cut, fill = cut), show.legend = FALSE, width = 1 ) + theme( aspect.ratio = 1) + labs( x = NULL, y = NULL) 
> bar + coord_flip() 
> bar + coord_polar()
> ```

### Box plot
> ```
> ggplot( data = mpg) + 
>   geom_boxplot( mapping = aes(
>     x = reorder(class, hwy, FUN = median), 
>     y = hwy 
>   )
> )
> ```

### Tile
> ```
> diamonds %>% 
>   count( color, cut) %>% 
>   ggplot( mapping = aes( x = color, y = cut)) + 
>     geom_tile( mapping = aes( fill = n))
> ```


# Data transformation
### Setup
> ```
> library(nycflights13)
> library(tidyverse)
> ```
### Types
> * `int` stands for integers. 
> * `dbl` stands for doubles, or real numbers. 
> * `chr` stands for character vectors, or strings. 
> * `dttm` stands for date-times (a date + a time).
> * `lgl` stands for logical, vectors that contain only TRUE or FALSE. 
> * `fctr` stands for factors, which R uses to represent categorical variables with fixed possible values. 
> * `date` stands for dates.

### Data manipulator
> * `filter()` Pick observations by their values. 
>   * `filter( flights, month %in% c( 11, 12))`
>   * `filter( flights, !( arr_delay > 120 | dep_delay > 120))`
>
>   * **`filter()` only includes rows where the condition is TRUE; it excludes both FALSE and NA values. If you want to preserve missing values, ask for them explicitly**

> * `arrange()` Reorder the rows.
>   * `arrange( flights, year, month, desc(day))`

> * `select()` Pick variables by their names. 
>   * `select(flights, year, day, everything())`
>   * `starts_with("abc")`
>   * `ends_with("xyz")`
>   * `contains("ijk")`
>   * `matches("(.)\\1")`

> * `mutate()` Create new variables with functions of existing variables. 
> * `transmute()` Create new variables and keep only them. 
>   * `transmute(flights, dep_time, hour = dep_time %/% 100, minute = dep_time %% 100)`
> * `summarize()` Collapse many values down to a single summary.
>   * `summarize(flights, delay = mean(dep_delay, na.rm = TRUE))`

# dplyr
## Parse a vector
  > **readr** uses UTF-8 everywhere:
* `readr()`
* `parse_integer()`
* `parse_double(" 1,23", locale = locale( decimal_mark = ","))`
* `parse_number( "123.456.789", locale = locale( grouping_mark = ".") )`
  > It ignores non-numeric characters before and after the number.
* `parse_logical()`
* `parse_datetime()` `parse_date()` `parse_time()`
  > `parse_date("01/02/15", "%m/%d/%y")
* `parse_character( x2, locale = locale( encoding = "Shift-JIS"))
  > `guess_encoding( charToRaw( x1))` Helping you figure out encoding. (Input accepts file or raw vector)
* `parse_factor()`
* `problems(x)` 
* `stop_for_problems(x)`
* `read_csv()`
  > `challenge <- read_csv(readr_example("challenge.csv"))`
  > ```
  > challenge <- read_csv( 
  >   readr_example("challenge.csv"), 
  >   col_types = cols( 
  >     x = col_double(), 
  >     y = col_character() 
  >   ) 
  > )
  > ```
  > ```
  > challenge2 <- read_csv(readr_example("challenge.csv"), 
  >   col_types = cols(.default = col_character()) 
  > )
  > ```

## Writing a File
* CSV
** `write_csv(challenge, "challenge.csv")`
* Excel
** `write_write_excel_csv(challenge, "challenge.csv")`
* RDS
** `write_rds(challenge, "challenge.rds")`
** `read_rds("challenge.rds")`

## Modify data layout
* Gathering
** `gather( '1999', '2000', key = "year", value = "cases")`
* Spreading
** `spread(table2, key = type, value = count)`
* Separate
** `table3 %>% separate(rate, into = c("cases", "population"), sep = "/", convert = TRUE)`
  > By default, separate() will split values wherever it sees a non-alphanumeric character.
  > It leaves the type of the column as is.
** `table3 %>% separate( year, into = c(" century", "year"), sep = 2)`
  > It will interpret the integers as positions to split at.
* Unite
** `table5 %>% unite(new, century, year)`
  > The default will place an underscore (_) between the values from different columns.
** `table5 %>% unite(new, century, year, sep = "")`
* Complete
** `stocks %>% complete(year, qtr)`
  > `complete()` takes a set of columns, and finds all unique combinations. 
  > It then ensures the original dataset contains all those values, filling in explicit **NAs** where necessary.

* `guess_parser()`
  > ```
  > guess_parser("2010-10-01") 
  > #>[1] "date"
  > ```
  > ```
  > str(parse_guess(" 2010-10-10"))
  > #>Date[1:1], format: "2010-10-10"
  > ```
  > The heuristic tries each of the following types, stopping when it finds a match: 
  > * **_logical_** Contains only “F”, “T”, “FALSE”, or “TRUE”. 
  > * **_integer_** Contains only numeric characters (and -). 
  > * **_double_** Contains only valid doubles (including numbers like 4.5e-5). 
  > * **_number_** Contains valid doubles with the grouping mark inside. 
  > * **_time_** Matches the default time_format. 
  > * **_date_** Matches the default date_format. 
  > * **_date-time_** Any ISO8601 date. 
  >
  > If none of these rules apply, then the column will stay as a vector of strings.


# Basic functions
* `seq(1, 10, length.out = 5)`
* `filter(mpg, year==1999 & cyl==4)`
* `View(nycflights13:: flights)`
* `tibble(x = c(1, NA, 3))`
* `cumsum(1:10)` 
* `median(x)` Value where 50% of x is above it, and 50% is below it.
* `quantile( x, 0.25)`
* `class(as.data.frame( tb))`


# Tips
### To see shortcuts
> Alt-Shift-K

### To check R version
> ```
> install.packages("rversions")
> sessionInfo()
> ```

### "==" is different from "near()"
> ```
> sqrt(2) ^ 2 == 2
> [1]False
> near(sqrt(2) ^ 2, 2)
> [1]True
> ```
> Computers use finite precision arithmetic (they obviously can’t store an infinite number of digits!) 
> so remember that every number you see is an approximation. Instead of relying on = =, use near():

### Any operation involving NA returns NA.
> ```
> NA + 10
> [1] NA
> NA = = NA
> [1] NA
> ```

### Missing values are always sorted at the end

# Sample codes

```
delays <- flights %>% 
  group_by( dest) %>% 
  summarize( 
    count = n(), 
    dist = mean( distance, na.rm = TRUE), 
    delay = mean( arr_delay, na.rm = TRUE) 
  ) %>% 
  filter( count > 20, dest != "HNL")
```
```
daily <- group_by( flights, year, month, day)
(per_day   <- summarize( daily, flights = n()))
(per_month <- summarize( per_day, flights = sum( flights)))
(per_year  <- summarize( per_month, flights = sum( flights)))
```
```
flights_sml %>% 
  group_by( year, month, day) %>% 
  filter( rank( desc( arr_delay)) < 10)
```
```
popular_dests %>% 
  filter( arr_delay > 0) %>% 
  mutate( prop_delay = arr_delay / sum( arr_delay)) %>% 
  select( year:day, dest, arr_delay, prop_delay)
```
```
ggplot( diamonds) + 
  geom_histogram( mapping = aes( x = y), binwidth = 0.5) + 
  coord_cartesian( ylim = c( 0, 50))
```
```
diamonds2 <- diamonds %>% 
  mutate( y = ifelse( y < 3 | y > 20, NA, y))
```
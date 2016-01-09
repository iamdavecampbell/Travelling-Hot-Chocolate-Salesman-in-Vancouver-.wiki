This code calls to googlemaps api to get (walking) distances [km] and durations [minutes] between the best hot chocolate cafes in Van (according to Van City Buzz: http://vancitybuzz.com/2015/12/best-hot-chocolate-vancouver/ )
End result is a matrix of distances and a matrix of duations to be used as part of the Travelling Salesman Problem.


These are the steps to this script.
1- querry googlemaps for (street) distances and travel times (ignoring time of day)
2- geocode the addresses into lattitude and longitude (easier to plot in R)
3- Perform the asymetric travelling salesman problem from an optimal starting point.
4- Make some plots

Jan 9 2016
Dave Campbell
twitter.com/@iamdavecampbell
www.stat.SFU.ca/~dac5
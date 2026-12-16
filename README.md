Hello, this incredible program will allow you to compare the similarity between GBIF records and iNaturalist observations. 
The function Compare_species_records() can create a map of the records for any year.
To use: 
Compare_species_records(
species = [Scientific name of desired species]
year = [Choose one year to retrieve records from]
)
I used this function to create all the maps on the poster, and you can generate maps for any species and year. 
The map also automatically calculates the Sorensen-Dice similarity index between the two: This function determines the similarity between two datasets. 
In this case, it creates two matricies of the latitude and longitude values of each point on the graph. 
Then it compares each point to the closest point in the other dataset. If they are within 5 kilometers of each other, it is scored as a match. 
Each matched point is counted only once, so A to B is counted, but point B back to A isn't.
The Sorensen-Dice formula: DSC = (2 * |A ∩ B|) / (|A| + |B|) 
It counts all the matched points as overlaps, and returns a number between 0 and 1 based on how many overlaps there are. 
An index of 0 means the two sets are completely unique, and 1 means they are identical. 
We can use this to see how similar the two datasets are.
They tend to be very similar if the native range of the species is small:
  If something only exists within a 5 km by 5km box, of course all the observations will be within 5km of each other. 

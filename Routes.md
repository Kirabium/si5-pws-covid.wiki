# Routes

### Worked on by Virgile-Giovanni Fantauzzi assisted by Gregory Hoareau, Aldric Ducreux and Brice Graulier

Our back-end server exposes multiple routes accessible for all of our data. Each of these route provide different information on the pandemic in France and its subregions. For every single route there is a _:page\_num_ (by Gregory Hoareau) path variable to expose data packs by the 20 to not overload the request. Each route also has the _:year/:month/:day_ (by Graulier Brice) path variable to expose data relating to that route on a specific date.

Each route has models related to them to easily identify the data it provides and help with the searching and filtering of information.

## Hospital Day

This route exposes the amount of people hospitalised in France each day. It gives information on the sex of admitted patients (_:page\_num/:sexe_ route by Graulier Brice) that day and the number of patients in reanimation.

## Incidence Day

This route exposes the new incidences of Covid-19 cases on given days. It has three sub routes for France, regions and departments, each of these having the path variables too. This lets us have information on a macro and microscale of the country.

## Incidence Week

This route is functionally the same as the incidence day route but with information on given weeks of the year. This route can still take a date path variable and will return the information on the week that date is in. 


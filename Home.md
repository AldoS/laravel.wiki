Welcome to the laravel wiki!

# Installation!
1. Download the project on project_path
1. Create New Database
1. Open file .env on project_path and set your DB connection
1. Open cmd and run
   * "cd project_path"
   * "php artsian migrate" this command will create our tables
   * "php artisan db:seed" this command will create fake data for properties table
   * "php artisan serve" we are ready to go!
# Some details about the tables
## Properties
Our properties will be saved here with Name, Description, Address and Image url.

We can search our Properties by a date range,
for example: Between 15 April - 25 April.
If a property (id:1) is available 10-17th April then the service will return dates available for property (id:1) --> 

available_from : 2018-04-15

available_to : 2018-04-17
## Availabilities:
In this table we should declare general availability of the property.

for example: 2018-01-01 - 2018-10-25
This example means that this property will open for reservations in these dates.

Property should exist, otherwise we cannot create availability!

If no availability is declared for a property then reservations are not allowed.
## Reservations:
This table will keep our reservations with Start Date to End Date and the Property Id.

We of course can delete our reservation by its ID.

Attention! A search control will take part before any reservation.


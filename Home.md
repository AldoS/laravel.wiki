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
## Table Properties
Our properties will be saved here with Name, Description, Address and Image url.
## Table Availabilities:
In this table we should declare general availability of the property for example: 2018-01-01 - 2018-10-25
This example means that this property will open for reservations in these dates.
## Table Reservations:
This table will keep our reservations with Start Date - End Date and the Property Id. We of course can delete our reservation by its ID.


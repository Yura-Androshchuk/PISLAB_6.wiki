## Restaurant project


![](https://i.ibb.co/rcHNM9H/restaurant-logo-template-260nw-1254530365.png)

## Purpose of creating
To make a website where u can registrate then authenticate and make orders in our restaurant.

## Developers
Androshchuk Yuri
Sutyr Kiril

## Main Functions
* Registration
* Authentication
* Adding, updating and deleting orders, menu and ingredients

## Project Structure
* Data access layer (DAL) - accessing data from database
  * Dao, Unit of work and Repository patterns were used.
  * Database - SqlServer.
  * Entity Framework Core 3.0.
* Business logic layer (BusinessLogic) - main business functionality
  * Has models which are mapped with DAL models.
  * DI in services.
  * Here you can find main functions as business logic.
* Presentation layer (PL) - Web API project.
  * Has models which are mapped with BLL models.
  * This is a layer with controllers.
  * We call Business logic functions in controllers here.
  * Constructor Injection, implement of IoC Containers.


*Angular was used to display models 
There are models, services, auth.component(to work with tokens and authentication)




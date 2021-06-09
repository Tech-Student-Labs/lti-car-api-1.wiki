USER STORIES [API]:

#1
As Todd
I want to see a full inventory of vehicles the company owns
so I can see if my car is already listed.

            --DONE--

#2
As Todd
I want to see a history of the cars I have submitted to the form
so that I don't submit a vehicle a second time.

        ACCEPTANCE CRITERIA:
            GIVEN the system is running and there is no submitted car by the user in the database
            WHEN a request for a list of submitted vehicles is made for the user
            THEN an empty list should be returned and status code 200 should be returned

            GIVEN the system is running and there is at least 1 submitted car by the user in the database
            WHEN a request for a list of submitted vehicles is made for the user
            THEN a non-empty list should be returned and status code 200 should be returned

#3
As Laura
I want to be able to create new model and year acceptance rules through the website
so that I can accept more types of vehicles.

        ACCEPTANCE CRITERIA:
            GIVEN the system is running
            WHEN wanting to not accept a certain vehicle model
            THEN vehicles with that model won't be added to the database and status code 406 should be returned

            GIVEN the system is running
            WHEN wanting to not accept a certain vehicle year
            THEN vehicles with that year won't be added to the database and status code 406 should be returned
            
            GIVEN the system is running and the user is an admin
            WHEN wanting to accept a certain vehicle model
            THEN vehicles with that model will be added to the database and status code 200 should be returned

            GIVEN the system is running and the user is an admin
            WHEN wanting to accept a certain vehicle year
            THEN vehicles with that year will be added to the database and status code 200 should be returned

#4
As Laura
I want to see the value of each vehicle in my inventory
so I can price the vehicles on my lot.

        ACCEPTANCE CRITERIA:
            GIVEN the system is running, there is at least 1 vehicle in the database, and the user is an admin
            WHEN wanting to set the price of a vehicle
            THEN a list of vehicles and their values should be shown to know what to set the price at and a status code 200 should be returned

#5
As Mary
I want to see a message that tells me why a car is not valid
so that I know why my submission is being rejected.

        ACCEPTANCE CRITERIA:
            GIVEN the system is running
            WHEN submitting a vehicle that is invalid
            THEN an error message with indicate why it is invalid and status code 406 should be returned

#6
As Todd
I want to be able to see information about the company I am submitting the car information to
so that I know it is a legitimate business.

#7
As Todd
I want to be able to send the business owner a message
so that I can ask a follow up question if my car is accepted or rejected.

#8
As Mary
I want to be able to access the website from my phone
so I can submit a vehicle while I'm away from home.

#9
As Mary
I want my choices of vehicle makes, models, and years to be automatically populated
so that I can easily pick my vehicle.

#10
As Laura
I want to be able to accept specific models of vehicles along with their year and make
so that I can accept a wider range of vehicles.

#11
As Laura
I want to be able to know the colors of the vehicles being submitted to the form
so that I can make better decisions about my inventory.

#12
As Laura
I want to be able to remove acceptance rules
so that I can stop accepting vehicles that are already in my inventory.

#13
As Laura
I want to be able to see a list of email addresses of customers who use the website
so that I can send them a newsletter.

#14
As Laura
I want to be able to see a picture of the vehicle submitted by the customer
so that I can manually reject a vehicle if it has damage.
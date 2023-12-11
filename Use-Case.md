# Use Case 
### Use Case ID : JHM_001
- Use case name : Authentication
- Actor : Client
- Main Scenario : Client can login.
- Basic Flow
    1. Client clicks on the login button.
    2. Client chooses whether to login via Google or LINE.
    3. System changes the page to to home page

***

### Use Case ID : JHM_002
- Use case name : Browsing service
- Actor : Client
- Main Scenario : Clients will use this case to browse services.
- Basic Flow
    1. Client searches with a search bar on the navigation bar.
    2. System changes the page to the search page.
    3. System filters out the services from the database according to the client's query.
    4. System displays the available services on the search page.
    5. Client adds more filters to the query.
    6. System updates the filtering services according to the new query.
    7. System displays the new filtered services.
- Alternative Scenario : Browsing unavailable service
- Alternative Flow
    1. Client searches with a search bar on the navigation bar.
    2. System changes the page to the search page.
    3. System filters out the services from the database according to the client's query.
    4. System cannot find the services that match the client's query.
    5. System shows the message to notify users that there are no matching services.

*** 

### Use Case ID : JHM_003
- Use case name : Reservation
- Actor : Client
- Main Scenario : Clients will use this use case to reserve services.
- Basic Flow
    1. Clients choose their preferred specialist on the service page.
    2. System displays available time.
    3. Client chooses their preferred time.
    4. System displays a confirmation form.
    5. Client clicks on the confirm button.
    6. System updates time slot available in the database.
    7. Database confirms.
    8. System displays a success message.
- Alternative Scenario : No available time that client preferred.
- Alternative Flow
    1. Clients choose their preferred specialist on the service page.
    2. System displays available time.
    3. Client has no preferred time.
    4. Client clicks on the back button.
    5. Clients choose their new specialist or new services.

*** 

### Use Case ID : JHM_004
- Use case name : Rate Service
- Actor : Client
- Main Scenario : Client rate service after they use that service.
- Basic Flow
    1. Clients go to my appointment page.
    2. Clients choose service that their want to rate
    3. System display rate service form.
    4. Clients rate the service.
    5. Client clicks on the submit rate button.
    6. System update rate of service provider that client used in database.
    7. Database confirm.
    8. System displays a success message.
- Alternative Scenario : Client does not complete the service.
- Alternative Flow
    1. System display not complete service message.

***

### Use Case ID : JHM_005
- Use case name : Set up Service
- Actor : Service Provider
- Main Scenario : Service Providers set up their services for reservation.
- Basic Flow
    1. Service provider login and authenticate.
    2. Service provider chooses set up service.
    3. System shows set up page.
    4. Service provider fills in services' information.
    5. Service provider select available date and time.
    6.  Service provider click finish set up.
    7. System update service record at services table in the database.
    8. Database confirm.
    9. System display success set up.
- Alternative Scenario : Service Providers do not type all fields of input.
- Alternative Flow
    1. Service provider login and authenticate.
    2. Service provider chooses setup service.
    3. System shows set up page.
    4. Service provider fills in services' information.
    5. Service provider click finish setup without selecting available date and time.
    6. System display a reminder/error message to select date and time.

***

# Use Case Diagram for Service Reservation
<img width="515" alt="Use Case Diagram for Service Reservation" src="https://github.com/J-Jullaphong/JongMaiHUB/assets/115008962/eac341c3-f3a7-41ea-9df8-d29f44142007">

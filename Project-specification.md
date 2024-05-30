# UML diagrams
##  Sequence Diagram
```mermaid
sequenceDiagram
    participant User
    participant App
    participant LocationService
    participant ClinicService
    participant Database

    User->>App: Launch App
    App->>User: Display Login/Registration Screen
    User->>App: Enter Credentials and Login
    App->>Database: Verify User Credentials
    Database-->>App: User Verified
    App->>User: Display Main Screen

    User->>App: Request Nearest Clinic
    App->>LocationService: Get User Location
    LocationService-->>App: User Location
    App->>ClinicService: Fetch Nearest Clinic
    ClinicService-->>App: Nearest Clinic Details
    App->>User: Display Nearest Clinic

    User->>App: Choose Specialist
    App->>ClinicService: Check Specialist Availability
    ClinicService-->>App: Specialist Availability
    App->>User: Display Specialist Availability

    User->>App: Book Appointment
    App->>ClinicService: Request Appointment Booking
    ClinicService->>Database: Store Appointment Details
    Database-->>ClinicService: Appointment Confirmed
    ClinicService-->>App: Appointment Confirmed
    App->>User: Display Booking Confirmation
```

## Activity Diagram
```mermaid
stateDiagram-v2
    [*] --> LaunchApp: Launch App       
    LaunchApp --> LoginScreen: Show Login/Registration Screen       
    LoginScreen --> LoginOrRegister: Enter Credentials       
    LoginOrRegister --> VerifyCredentials: Verify Credentials       
    VerifyCredentials --> ValidCredentials: Valid?       
    ValidCredentials --> MainScreen: Show Main Screen       
    VerifyCredentials --> InvalidCredentials: Invalid?       
    InvalidCredentials --> Error: Show Error Message

    MainScreen --> RequestClinic: Request Nearest Clinic       
    RequestClinic --> GetLocation: Get User Location       
    GetLocation --> FetchClinic: Fetch Clinic Details       
    FetchClinic --> ShowClinic: Show Clinic       

    ShowClinic --> ChooseSpecialist: Choose Specialist       
    ChooseSpecialist --> CheckAvailability: Check Availability       
    CheckAvailability --> ShowAvailability: Show Availability       

    ShowAvailability --> BookAppointment: Book Appointment       
    BookAppointment --> RequestBooking: Request Booking       
    RequestBooking --> ConfirmBooking: Confirm Booking       
    ConfirmBooking --> ShowConfirmation: Show Confirmation       

    MainScreen --> ViewAppointments: View Appointments       
    ViewAppointments --> ChooseAppointment: Choose Appointment       
    ChooseAppointment --> CancelAppointment: Cancel Appointment       
    CancelAppointment --> ConfirmCancellation: Confirm Cancellation       
    ConfirmCancellation --> ShowCancellation: Show Cancellation       

    Error --> [*]       
    ShowConfirmation --> [*]       
    ShowCancellation --> [*]       
```

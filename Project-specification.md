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
graph TD;
    A[Start] --> B[Login/Register]
    B --> |Login| C[Enter Username & Password]
    B --> |Register| D[Enter Username, Password, Name, Surname, Address]
    C --> E{Login Successful?}
    D --> E
    E -->|Yes| F[Main Menu]
    E -->|No| B
    F --> G[View Clinic Information]
    F --> H[Schedule Appointment]
    F --> J[Cancel Appointment]
   
```

## Class Diagram

```mermaid
classDiagram
    class ViewController {
        +imageView: UIImageView
        +viewDidLoad(): void
    }

    class ClientController {
        -database: DatabaseManager
        +registerUser(login: String, passHash: String, clinicId: Int, name: String, address: String, addressCoords: String): Client
        +getUserById(userId: Int): Client
        +getUserByLogin(login: String): Client
    }
    
    class ClinicController {
        -database: DatabaseManager
        +addClinic(name: String, address: String, description: String, addressCoords: String, isPediatric: Bool, isHospital: Bool): Clinic
        +getAllClinics(): [Clinic]
        +getClinicById(clinicId: Int): Clinic
    }
    
    class AppointmentController {
        -database: DatabaseManager
        -appointments: [Appointment]
        +createAppointment(clientId: Int, clinicId: Int, departmentId: Int, doctorName: String, date: Date, address: String): Int
        +cancelAppointment(appointmentId: Int): Bool
        +rescheduleAppointment(appointmentId: Int, newDateString: String): Bool
        +getAppointmentById(appointmentId: Int): Appointment
        +addAppointment(appointment: Appointment): void
        +getAppointmentsByClientId(clientId: Int): [Appointment]
    }
    
    class DepartmentController {
        -database: DatabaseManager
        +addDepartment(clinicId: Int, specialization: String): Department
        +getDepartmentsByClinicId(clinicId: Int): [Department]
        +getDepartmentById(id: Int): Department
    }
    
    class Validator {
        +CITIES: [String]
        +isEmpty(text: String): Bool
        +isStrongPassword(password: String): Bool
        +passwordsMatch(password: String, confirmPassword: String): Bool
        +containsOnlyLetters(text: String): Bool
        +containsOnlyNumbers(text: String): Bool
    }

    ClientController "1" --> "*" DatabaseManager : uses
    ClinicController "1" --> "*" DatabaseManager : uses
    AppointmentController "1" --> "*" DatabaseManager : uses
    DepartmentController "1" --> "*" DatabaseManager : uses

    class DatabaseManager {
        +shared: DatabaseManager
        +addUser(user: Client): Int
        +getUserById(userId: Int): Client
        +getUserByLogin(login: String): Client
        +addClinic(clinic: Clinic): void
        +getAllClinics(): [Clinic]
        +getClinicById(clinicId: Int): Clinic
        +addAppointment(appointment: Appointment): Int
        +deleteAppointment(appointmentId: Int): Bool
        +rescheduleAppointment(appointmentId: Int, newDateString: String): Bool
        +getAppointmentById(appointmentId: Int): Appointment
        +getAppointmentsByUserId(clientId: Int): [Appointment]
        +addDepartment(department: Department): void
        +getDepartmentsByClinicId(clinicId: Int): [Department]
        +getDepartmentById(id: Int): Department
    }

    class Client {
        +id: Int
        +login: String
        +passHash: String
        +clinicId: Int
        +name: String
        +address: String
    }
    
    class Clinic {
        +id: Int
        +name: String
        +address: String
        +description: String
        +addressCoords: String
        +isPediatric: Bool
        +isHospital: Bool
    }

    class Appointment {
        +id: Int
        +clientId: Int
        +clinicId: Int
        +departmentId: Int
        +doctorName: String
        +date: String
    }

    class Department {
        +id: Int
        +clinicId: Int
        +specialization: String
    }

    class LoginRegisterViewController {
        -isAgreed: Bool
        -isSuccessful: Bool
        -selectedClinic: Clinic?
        -segmentedControl: UISegmentedControl
        -loginTextField: UITextField
        -passwordTextField: UITextField
        -loginButton: UIButton
        -agreementSwitch: UISwitch
        -registerView: UIView
        -registerLoginTextField: UITextField
        -registerPasswordTextField: UITextField
        -registerConfirmPasswordTextField: UITextField
        -nameTextField: UITextField
        -surnameTextField: UITextField
        -streetTextField: UITextField
        -houseNumberTextField: UITextField
        -cityTextField: UITextField
        -registerButton: UIButton
        -selectClinicButton: UIButton
        -clinics: [Clinic]
        +viewDidLoad(): void
        +updateView(): void
        +loginButtonTapped(_ sender: UIButton): void
        +registerButtonTapped(_ sender: UIButton): void
        +hashPassword(_ password: String): String
        +addressToCoords(address: String, completion: @escaping (CLLocationCoordinate2D?, Error?) -> Void): void
        +showError(_ message: String): void
        +prepare(for segue: UIStoryboardSegue, sender: Any?): void
        +shouldPerformSegue(withIdentifier identifier: String, sender: Any?): Bool
        +selectClinicTapped(_ sender: UIButton): void
        +clinicSelected(_ clinic: Clinic): void
    }

    class ClientInfoViewController {
        -user: Client!
        -clinic: Clinic!
        -departments: [Department] = []
        -appointments: [Appointment] = []
        +viewDidLoad(): void
        +loadData(): void
        +prepare(for segue: UIStoryboardSegue, sender: Any?): void
        +shouldPerformSegue(withIdentifier identifier: String, sender: Any?): Bool
        +displayAppointmentDetails(_ appointment: Appointment): void
    }
    
    class ClinicsViewController {
        -clinics: [Clinic] = []
        -selectedClinic: Clinic?
        +updateClinicDetails(with clinic: Clinic?): void
        +chooseButtonTapped(_ sender: UIButton): void
    }
    
    class ClinicsMapViewController {
        -clinics: [Clinic] = []
        -selectedClinic: Clinic!
        -locationManager: CLLocationManager!
        +parseCoordinates(from addressCoords: String): CLLocationCoordinate2D?
        +highlightNearestClinic(to userLocation: CLLocationCoordinate2D): void
    }
    
    class EditAppointmentViewController {
        +datePicker: UIDatePicker
        +viewDidLoad(): void
        +datePickerChanged(_ picker: UIDatePicker): void
        +editAppointment(_ sender: Any): void
    }
    
    class CreateAppointmentViewController {
        +appointment: Appointment
        +departments: [Department]
        +viewDidLoad(): void
        +setupTableView(): void
        +chooseDepartment(_ sender: Any): void
        +newAppointment(_ sender: Any): void
        +datePickerChanged(_ picker: UIDatePicker): void
        +showError(_ message: String): void
    }

    ViewController <|-- LoginRegisterViewController
    LoginRegisterViewController <-- ClientInfoViewController
    LoginRegisterViewController <-- ClinicsViewController
    LoginRegisterViewController <-- ClinicsMapViewController
    ClientInfoViewController <-- EditAppointmentViewController
    ClientInfoViewController <-- CreateAppointmentViewController
    ClinicsViewController <-- ClinicsMapViewController
    ClinicsViewController <-- ClientInfoViewController
```

## Component diagram
<img width="640" alt="Снимок экрана 2024-05-30 в 16 14 00" src="https://github.com/fpmi-tp2024/tpmp-gpd-lab10-hryakopluxi/assets/60287872/cfb7ed72-d000-433d-9057-012174756d90">

## Deployment diagram
<img width="356" alt="Снимок экрана 2024-05-30 231910" src="https://github.com/fpmi-tp2024/tpmp-gpd-lab10-hryakopluxi/assets/60287872/c84d5a51-65c3-49cb-b51e-4360fb2589db">


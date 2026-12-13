# Pet Feeder API

API REST ASP.NET Core pentru un prototip de hranitor automat. API-ul primeste cereri HTTP si trimite comenzi catre dispozitivul `PetfeederV1` prin Azure IoT Hub.

> **Stadiu:** prototip. Repository-ul contine backend-ul API, nu si firmware-ul dispozitivului sau logica de programare a meselor.

## Functionalitati implementate

- Verificarea disponibilitatii API-ului.
- Testarea conexiunii la Azure IoT Hub.
- Trimiterea unui mesaj de test catre `PetfeederV1`.
- Trimiterea comenzii manuale `FEED_NOW` catre dispozitiv.
- Swagger UI in mediul `Development`.

API-ul confirma trimiterea mesajului catre IoT Hub. Nu confirma ca dispozitivul a primit comanda, a actionat motorul sau a distribuit efectiv hrana.

## Tipuri de task-uri

| Tip | Comportament in proiect |
|---|---|
| **Programate** | Nu sunt implementate. Nu exista scheduler, serviciu de fundal, program zilnic sau configuratie pentru ore si portii. API-ul nu hraneste animalul automat la ore stabilite. |
| **Sporadice / la cerere** | Nu exista declansatoare automate pentru evenimente sporadice. Actiunile ocazionale sunt pornite din exterior prin apeluri API. Endpointurile de testare pot fi folosite pentru verificari sau depanare. |
| **Manuale** | `POST /api/Feeder/feedNow` trimite comanda `FEED_NOW` catre dispozitivul IoT Hub `PetfeederV1`, la cererea explicita a unui client. |

Pentru hranire programata ar trebui adaugate o componenta de planificare, configurarea orelor si portiilor, persistenta programului si confirmarea executiei de catre dispozitiv. Aceste functii nu fac parte din versiunea actuala.

## Arhitectura

```mermaid
flowchart LR
    Client["Client HTTP / Swagger"] --> API["ASP.NET Core API"]
    API --> Controller["FeederController"]
    Controller --> Service["IoTHubService"]
    Service --> Hub["Azure IoT Hub"]
    Hub --> Device["PetfeederV1"]
```

Fluxul comenzii manuale:

```mermaid
sequenceDiagram
    actor Client
    participant API as FeederController
    participant Service as IoTHubService
    participant Hub as Azure IoT Hub
    participant Device as PetfeederV1
    Client->>API: POST /api/Feeder/feedNow
    API->>Service: SendFeedNowCommandAsync()
    Service->>Hub: SendAsync("PetfeederV1", "FEED_NOW")
    Hub-->>Device: mesaj cloud-to-device
    Service-->>API: trimitere finalizata
    API-->>Client: HTTP 200
    Note over Device,Client: Raspunsul HTTP nu confirma distribuirea hranei
```

## Endpoint-uri

Prefixul rutelor este `/api/Feeder`.

| Metoda | Endpoint | Descriere |
|---|---|---|
| `GET` | `/api/Feeder/status` | Verifica daca API-ul raspunde. |
| `GET` | `/api/Feeder/test-connection` | Incearca deschiderea conexiunii la IoT Hub; raspunde cu `200` la succes sau `500` la esec. |
| `POST` | `/api/Feeder/send-test-message` | Trimite un mesaj de diagnostic catre `PetfeederV1`; raspunde cu `200` la succes sau `500` la exceptie. |
| `POST` | `/api/Feeder/feedNow` | Trimite comanda `FEED_NOW`; raspunde cu `200` dupa trimiterea mesajului sau `500` la exceptie. |

Swagger UI este activ doar in mediul `Development`. Profilul `https` porneste aplicatia la `https://localhost:7203` si `http://localhost:5202`; Swagger este disponibil la `/swagger`.

## Tehnologii

| Componenta | Versiune / rol |
|---|---|
| .NET / ASP.NET Core | `net7.0` |
| `Microsoft.Azure.Devices` | `1.39.0`, comunicare cu Azure IoT Hub |
| `Microsoft.AspNetCore.OpenApi` | `7.0.20`, suport OpenAPI |
| `Swashbuckle.AspNetCore` | `6.5.0`, Swagger UI |

> .NET 7 nu mai este suportat. Pentru mentenanta si remedieri de securitate, proiectul ar trebui actualizat la o versiune .NET suportata.

## Configurare si rulare

### Cerinte

- .NET SDK compatibil cu `net7.0`.
- Azure IoT Hub.
- Dispozitiv inregistrat in IoT Hub cu identitatea `PetfeederV1`.
- Connection string de serviciu IoT Hub.

Connection string-ul nu trebuie salvat in Git. In Development, il poti stoca local cu .NET User Secrets:

```bash
cd DogFeederAPI2
dotnet user-secrets init
dotnet user-secrets set "IoTHub:ConnectionString" "<connection-string>"
dotnet run --launch-profile https
```

Alternativ, configureaza variabila de mediu `IoTHub__ConnectionString` (separatorul dublu underscore corespunde cheii `IoTHub:ConnectionString`):

macOS / Linux:

```bash
export IoTHub__ConnectionString='<connection-string>'
dotnet run --project DogFeederAPI2/DogFeederAPI2.csproj --launch-profile https
```

PowerShell:

```powershell
$env:IoTHub__ConnectionString = "<connection-string>"
dotnet run --project DogFeederAPI2/DogFeederAPI2.csproj --launch-profile https
```

## Securitate si limitari

- Endpoint-urile nu au autentificare; nu expune API-ul direct pe internet fara autentificare si restrictii de retea.
- Connection string-ul IoT Hub este secret. Foloseste User Secrets, variabile de mediu sau un serviciu de secrete si nu il publica in repository.
- Comenzile sunt trimise catre dispozitiv fara confirmare de executie (fire-and-forget).
- Nu exista istoric persistent al hranirilor, jurnalizare dedicata, limite de portii sau validare a starii fizice a distribuitorului.
- ID-ul dispozitivului `PetfeederV1` este definit in cod.
- Repository-ul nu contine firmware, configuratie hardware sau teste automate pentru API.

## Structura proiectului

```text
Pet-Feeder/
├── README.md
└── DogFeederAPI2/
    ├── Controllers/
    │   └── DeviceController.cs   # FeederController si endpoint-uri HTTP
    ├── Services/
    │   └── IoTHubService.cs      # conexiune si mesaje catre IoT Hub
    ├── Program.cs                # configurare DI, Swagger si pipeline HTTP
    ├── DogFeederAPI2.csproj
    ├── Properties/
    │   └── launchSettings.json
    └── appsettings*.json
```

## Pasi urmatori

- Implementarea unui program de hranire si a unui serviciu de fundal.
- Confirmarea rezultatului comenzii de catre dispozitiv.
- Protejarea endpoint-urilor cu autentificare si autorizare.
- Mutarea proiectului de pe .NET 7 la o versiune suportata.
- Adaugarea testelor automate si a unui istoric al hranirilor.
- Adaugarea firmware-ului si a documentatiei hardware, daca fac parte din scopul proiectului.

## Siguranta animalului

Nu te baza pe acest prototip ca unica sursa de hrana. Verifica fizic functionarea dispozitivului si pastreaza o metoda alternativa de hranire, mai ales inainte de a lasa animalul nesupravegheat.

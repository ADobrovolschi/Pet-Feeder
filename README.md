# Pet Feeder API

API ASP.NET Core pentru un prototip de hranitor automat. Aplicatia expune endpointuri HTTP si trimite mesaje catre un dispozitiv conectat prin Azure IoT Hub.

> **Stadiu:** prototip. Repository-ul contine API-ul, dar nu si firmware-ul dispozitivului sau logica de programare a meselor.

## Functionalitati implementate

- Verificarea disponibilitatii API-ului.
- Testarea conexiunii la Azure IoT Hub.
- Trimiterea unui mesaj de test catre dispozitivul `PetfeederV1`.
- Trimiterea comenzii manuale `FEED_NOW` catre dispozitiv.
- Swagger disponibil in mediul Development.

API-ul confirma trimiterea mesajului catre IoT Hub; nu confirma ca dispozitivul a executat comanda sau ca hrana a fost efectiv distribuita.

## Tipuri de task-uri

| Tip | Comportament in proiect |
|---|---|
| **Programate** | Nu sunt implementate. Nu exista un scheduler, un serviciu de fundal, un program zilnic sau configuratie pentru ore si portii. Prin urmare, API-ul nu hraneste animalul automat la ore stabilite. |
| **Sporadice / la cerere** | Nu exista declansatoare automate pentru evenimente sporadice. Actiunile ocazionale sunt pornite din exterior prin apelarea endpointurilor API; `test-connection` si `send-test-message` sunt utile pentru diagnostic. |
| **Manuale** | `POST /api/feeder/feedNow` trimite comanda `FEED_NOW` catre dispozitivul IoT Hub `PetfeederV1`. Este o comanda explicita, initiata de un client al API-ului. |

Pentru hranire programata ar trebui adaugata ulterior o componenta de planificare (de exemplu un serviciu de fundal), configurarea programului si mecanisme de persistenta si confirmare a executiei. Aceste componente nu fac parte din versiunea actuala.

## API

Prefixul endpointurilor este `/api/feeder`.

| Metoda | Endpoint | Descriere |
|---|---|---|
| `GET` | `/api/feeder/status` | Verifica daca API-ul raspunde. |
| `GET` | `/api/feeder/test-connection` | Incearca o conexiune la IoT Hub; raspunde cu `200` la succes sau `500` la esec. |
| `POST` | `/api/feeder/send-test-message` | Trimite un mesaj de diagnostic catre `PetfeederV1`. |
| `POST` | `/api/feeder/feedNow` | Trimite comanda `FEED_NOW` catre `PetfeederV1`. |

Swagger este activ doar cand aplicatia ruleaza in mediul `Development`.

## Arhitectura

```text
Client HTTP
    |
    v
FeederController
    |
    v
IoTHubService ---> Azure IoT Hub ---> dispozitivul PetfeederV1
```

- `Program.cs` configureaza controller-ele, Swagger si serviciul IoT Hub.
- `Controllers/DeviceController.cs` contine controller-ul `FeederController` si rutele HTTP.
- `Services/IoTHubService.cs` testeaza conexiunea si trimite mesajele catre dispozitiv.

In prezent nu sunt implementate istoric persistent al hranirilor, jurnalizare dedicata a comenzilor, confirmari de la dispozitiv sau configurare hardware/firmware in acest repository.

## Cerinte

- .NET SDK compatibil cu `net7.0`.
- Un Azure IoT Hub si un dispozitiv inregistrat cu identitatea `PetfeederV1`.
- Un connection string de serviciu IoT Hub furnizat local prin configuratie securizata.

> .NET 7 nu mai este suportat. Tinta proiectului va trebui actualizata la o versiune .NET suportata pentru mentenanta si remedieri de securitate.

## Configurare si rulare

Connection string-ul **nu trebuie salvat in Git**. Furnizeaza-l prin variabila de mediu `IoTHub__ConnectionString` (separatorul dublu underscore corespunde cheii `IoTHub:ConnectionString` din configuratia .NET).

macOS / Linux:

```bash
export IoTHub__ConnectionString='HostName=<hub>.azure-devices.net;SharedAccessKeyName=<policy>;SharedAccessKey=<key>'
dotnet run --project DogFeederAPI2/DogFeederAPI2.csproj
```

PowerShell:

```powershell
$env:IoTHub__ConnectionString = "HostName=<hub>.azure-devices.net;SharedAccessKeyName=<policy>;SharedAccessKey=<key>"
dotnet run --project DogFeederAPI2/DogFeederAPI2.csproj
```

Inlocuieste valorile dintre `<...>` cu datele IoT Hub-ului tau. Nu publica connection string-ul si nu il adauga in fisiere versionate. In Development, interfata Swagger este disponibila la `/swagger` pe adresa afisata de aplicatie la pornire.

## Structura proiectului

```text
DogFeederAPI2/
├── Controllers/
│   └── DeviceController.cs
├── Services/
│   └── IoTHubService.cs
├── Program.cs
├── DogFeederAPI2.csproj
└── appsettings*.json
```

## Limitari cunoscute si pasi urmatori

- Implementarea unui program de hranire si a unui serviciu de fundal.
- Confirmarea rezultatului comenzii de catre dispozitiv.
- Validarea conexiunii si a configuratiei obligatorii la pornirea API-ului.
- Mutarea proiectului de pe .NET 7 la o versiune suportata.
- Adaugarea testelor automate si a unui istoric al hranirilor.
- Adaugarea firmware-ului si a documentatiei hardware, daca fac parte din scopul proiectului.

## Siguranta animalului

Nu te baza pe acest prototip ca unica sursa de hrana. Verifica fizic functionarea dispozitivului si pastreaza o metoda alternativa de hranire, mai ales inainte de a lasa animalul nesupravegheat.

# Web API LogisticsEngine

I controller in WebApi non implementano regole di business: costruiscono command o query e li inviano a MediatR tramite `IMediatr`. Gli handler coordinano dominio e repository.

## Requisiti

- .NET SDK 10 installato.
- Esecuzione dalla cartella `backend` del repository.

## Avvio

```sh
cd backend
dotnet run --project src/LogisticsEngine.Api --launch-profile http
```

Il profilo `http` avvia l'API su `http://localhost:5003`. Per il profilo HTTPS usa `https://localhost:7259` (e HTTP su `5003`).

All'avvio, il container DI verifica scope e costruibilità dei servizi. `AddApplication()` registra handler MediatR, validator e Domain Service; `AddInfrastructure()` collega i repository JSON. I dati si trovano in `backend/data`, accanto a `src` e `tests`.

## Swagger UI e OpenAPI

In ambiente `Development` la documentazione interattiva è disponibile qui:

```text
http://localhost:5003/swagger
```

Swagger UI è esposta solo in sviluppo.
In sviluppo, CORS consente solo gli origin dei due profili locali (`http://localhost:5003` e `https://localhost:7259`). Questo copre anche il caso in cui una pagina Swagger aperta su HTTP segua la redirezione dell'API verso HTTPS, cambiando porta/origin. In produzione questa policy non è attiva: configura gli origin reali dei client browser prima di abilitarli.

## Versionamento API

Gli endpoint pubblici usano il prefisso `/api/v1`. La versione è parte dell'URL per rendere chiaro quale contratto usa il client e consentire l'introduzione di una versione incompatibile senza cambiare subito i client esistenti.

Per aggiungere una versione incompatibile:

1. mantieni `/api/v1` disponibile per i client esistenti;
2. crea controller e contratti v2 sotto `/api/v2`;
3. registra un documento OpenAPI `v2` e aggiungilo al selettore di Swagger UI;
4. comunica la deprecazione di v1 e una data di rimozione prima di ritirarla.

Per modifiche compatibili, preferisci aggiungere campi opzionali o nuovi endpoint alla versione attuale. Evita di cambiare il significato o il tipo di campi già pubblicati.

## Endpoint Hub v1

| Metodo | Percorso | Funzione |
|---|---|---|
| `GET` | `/api/v1/hubs` | Elenca gli Hub |
| `GET` | `/api/v1/hubs/{id}` | Cerca per ID |
| `GET` | `/api/v1/hubs/by-name/{name}` | Cerca per nome |
| `POST` | `/api/v1/hubs` | Crea un Hub |
| `PUT` | `/api/v1/hubs/{id}` | Aggiorna nome e zona |
| `DELETE` | `/api/v1/hubs/{id}` | Elimina un Hub |
| `GET` | `/api/v1/hubs/algorithms/groups-by-zone` | Raggruppa per zona |
|

Usa gli ID realmente restituiti dalla creazione degli Hub.

## Endpoint Shipment v1

| Metodo | Percorso | Funzione |
|---|---|---|
| `GET` | `/api/v1/shipments` | Elenca le spedizioni |
| `GET` | `/api/v1/shipments/{id}` | Cerca per ID |
| `POST` | `/api/v1/shipments` | Crea una spedizione |
| `PUT` | `/api/v1/shipments/{id}/status` | Richiede una transizione di stato |
| `DELETE` | `/api/v1/shipments/{id}` | Elimina una spedizione |

Gli enum sono serializzati come stringhe. Per lo stato sono disponibili `Created`, `InTransit`, `Delivered` e `Cancelled`; le transizioni consentite sono verificate dall'entità Shipment.

## Convenzioni e buone pratiche

Queste convenzioni sono applicate agli endpoint v1:

- **Risorse e verbi HTTP:** nomi plurali (`hubs`, `shipments`) e semantica standard: `GET` legge, `POST` crea, `PUT` sostituisce o aggiorna, `DELETE` elimina.
- **Contratti HTTP separati dal dominio:** le request HTTP sono record in `Api/Contracts`; le risposte sono DTO dell'Application. Non si espongono direttamente entità e value object.
- **Validazione nel posto giusto:** gli input passano ai validator FluentValidation e alle invarianti del Domain. Il controller si limita a inoltrare la richiesta.
- **Status coerenti:** `201 Created` per la creazione, con `Location`; `204 No Content` per aggiornamenti/eliminazioni; `400` per input o regole non validi; `404` per risorse mancanti.
- **Errori uniformi:** i fallimenti applicativi sono restituiti come `ProblemDetails`, non come messaggi testuali ad hoc.
- **HTTPS e documentazione:** HTTPS redirection è attiva; Swagger UI e la specifica sono esposte in sviluppo.
- **Health check:** `GET /health` consente un controllo minimo che il processo API risponda.

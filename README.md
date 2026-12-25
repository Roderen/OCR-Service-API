# OCR Service API

An ASP.NET Core API for processing the machine-readable zone (MRZ) on identity documents and comparing selfies with document portraits. The API delegates text recognition to a [Python OCR service](ocr-service/README.md), stores processed document records in PostgreSQL, and uses Amazon Rekognition for face comparison.

MRZ processing and face comparison are independent operations. Document authenticity checks and liveness detection are outside the current scope.

## Architecture

```mermaid
flowchart LR
    client[Client]

    subgraph api[ASP.NET Core API]
        mrz["POST /api/ocr/mrz-code"]
        face["POST /api/face/compare"]
    end

    subgraph python[Python OCR service]
        photo["POST /photo-definition"]
        ocr["POST /ocr (PaddleOCR)"]
    end

    client -->|Document photo and country code| mrz
    client -->|Selfie and document photo| face

    mrz -->|1. Look up photo country| photo
    photo -->|Reverse geocode EXIF GPS| geo[Nominatim]
    mrz -->|2. Recognize text if country codes match| ocr
    mrz -->|3. Save validated MRZ record| db[(PostgreSQL)]

    face -->|CompareFaces| aws[Amazon Rekognition]
```

For MRZ processing, the API first checks the country associated with the photo's EXIF GPS coordinates. If it matches the requested country code, the API calls PaddleOCR through the Python service. It parses the MRZ, checks the expiry date and the document number check digit, and saves the record to PostgreSQL.

## Run with Docker Compose

### Prerequisites

- Docker with the Compose plugin.
- .NET 10 SDK for running the API locally and applying EF Core migrations from the host.

### Get the ImageSharp license

The API references ImageSharp 4.1.0, which requires a Six Labors license at build time. [ImageSharp licensing documentation](https://docs.sixlabors.com/articles/imagesharp/#license)

1. To request a Community license for this public repository, choose the source-available project option and enter `OCR-Service-API` in **Assembly names**. [Six Labors Community license form](https://licensing.sixlabors.com/)
2. Enter the public repository URL in **Organization or Project Website** and submit the form. [Project repository](https://github.com/Roderen/OCR-Service-API)
3. Save the license issued by Six Labors as `OCR-Service-API/sixlabors.lic`, next to `OCR-Service-API/OCR-Service-API.csproj`.

Run the commands from the repository root unless a step changes directories.

### Configure the environment

Create `OCR-Service-API/.env` from the example if you do not already have one. The C# API loads it from the project directory, and the Compose commands below pass the same file explicitly.

```sh
test -f OCR-Service-API/.env || cp OCR-Service-API/.env.example OCR-Service-API/.env
openssl rand -base64 32
```

Set `ENCRYPTION_KEY` to the generated value. Configure `POSTGRES_DB`, `POSTGRES_USER`, and `POSTGRES_PASSWORD`. To use face comparison, also set `AWS__AccessKey`, `AWS__SecretKey`, and `AWS__Region`.

### Development

Start PostgreSQL and the Python OCR service in Docker.

```sh
docker compose --env-file OCR-Service-API/.env up -d postgres ocr-service
```

For a new database, [apply the migrations](#apply-the-database-migrations) once PostgreSQL is ready.

In `OCR-Service-API/.env`, set `ConnectionStrings__DefaultConnection` to use `Host=localhost` and the database name and credentials configured above. Set `OcrService__Url=http://localhost:8000`.

Start the C# API.

```sh
cd OCR-Service-API
dotnet run --launch-profile http
```

### Full stack in Docker

Stop the local C# API if it is using port `5107`. From the repository root, start PostgreSQL, Python OCR service and C# API.

```sh
docker compose --env-file OCR-Service-API/.env up -d --build
```

For a new database, [apply the migrations](#apply-the-database-migrations) once PostgreSQL is ready and before testing MRZ processing.

### Apply the database migrations

Install the EF Core CLI if it is not already available.

```sh
dotnet tool install --global dotnet-ef --version 10.0.9
```

Apply the migrations from the host. The connection string below uses the development defaults from `.env.example`. Substitute your local values if you changed them.

```sh
dotnet ef database update --project OCR-Service-API \
  --connection 'Host=localhost;Port=5432;Database=taskmanager;Username=postgres;Password=postgres'
```

The API expects migrations to be applied before processing documents. On an existing database, the `RestoreOrUpdateModel` migration drops the legacy `Tasks` table.

### Check the services

```sh
curl -fsS http://localhost:8000/health
curl -fsS http://localhost:5107/openapi/v1.json
```

PaddleOCR may download models on the first startup. A `200 OK` response from `/health` confirms that PaddleOCR has initialized.

In the `Development` environment, the API serves [Scalar](http://localhost:5107/scalar) and the [OpenAPI specification](http://localhost:5107/openapi/v1.json).

## API configuration

| Setting | Purpose |
| --- | --- |
| `ConnectionStrings__DefaultConnection` | PostgreSQL connection string. Use `localhost` on the host or `postgres` inside Compose. |
| `OcrService__Url` | Python service URL. Defaults to `http://localhost:8000`. Compose sets it to `http://ocr-service:8000`. Each HTTP call has a 60-second timeout. |
| `ENCRYPTION_KEY` | A Base64-encoded 32-byte key used to encrypt document numbers and compute duplicate lookup hashes. Keep the same key when using an existing database. |
| `AWS__AccessKey`, `AWS__SecretKey`, `AWS__Region` | Amazon Rekognition configuration for face comparison. The AWS credentials need permission to call `rekognition:CompareFaces`. |
| `OcrService__InternalToken` | Optional value sent by the C# client as `X-Internal-Token`. The existing `OCR_INTERNAL_TOKEN` variable is a separate setting, and the Python service does not enforce either value. |

## HTTP endpoints

### `POST /api/ocr/mrz-code`

Upload a photo of the document side or page with a visible MRZ. Send the image as the `back` field in `multipart/form-data` and pass `countryCode` in the query string. The comparison is case-sensitive. Use the lowercase code returned by geocoding, such as `de`.

```sh
curl -i 'http://localhost:5107/api/ocr/mrz-code?countryCode=de' \
  -F 'back=@synthetic-document.jpg'
```

For this example, use a [synthetic document](https://github.com/Roderen/Synthetic-Documents) with a readable MRZ, a valid expiry date, and test EXIF GPS coordinates that resolve to Germany. The country code comes from the photo metadata and describes the reported capture location.

The API re-encodes the photo as JPEG and limits the longest side to 1,600 pixels. After the country check and OCR, it parses the MRZ and checks the document's expiry date and document number check digit. The format detector recognizes TD1, TD2, TD3, MRVA, and MRVB layouts.

The API stores the name, birth date, expiry date, encrypted document number, and an HMAC-SHA-256 lookup hash in `Documents`. Name and date fields are stored in plaintext.

| Response | Meaning |
| --- | --- |
| `200 OK` | The document was saved. The response body contains `Document processed successfully.` |
| `400 Bad Request` | The request is missing `back` or `countryCode`. ASP.NET Core returns validation details. |
| `400 Bad Request` | The country codes differ. The response contains `You have been assigned for a manual review`. This is a response message only. |
| `400 Bad Request` | The document number already exists. The response contains `Document already exist`. |
| `400 Bad Request` | Image processing, MRZ validation, an upstream OCR call, or a database operation failed. The response contains the error message. |

### `POST /api/face/compare`

Upload two JPEG or PNG files. Send the selfie in `selfie` and the front of the document in `front`.

```sh
curl -i http://localhost:5107/api/face/compare \
  -F 'selfie=@selfie.jpg' \
  -F 'front=@document-front.jpg'
```

The API calls Amazon Rekognition with a similarity threshold of `80`. A successful response includes the similarity score of the first returned match and a `match` flag.

```json
{
  "similarity": 96.4,
  "match": true
}
```

If Rekognition returns an empty match list, the API returns `{"similarity":0,"match":false}`. Missing upload fields produce `400 Bad Request`. An unhandled Rekognition error can produce `500 Internal Server Error`. [Amazon Rekognition CompareFaces API](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_CompareFaces.html)

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| ImageSharp fails during the build | Confirm that `sixlabors.lic` is beside the API project file and is valid for the build. |
| The API cannot connect to PostgreSQL | Check the host, port, database name, and credentials. PostgreSQL uses `POSTGRES_*` to initialize an empty data volume. |
| `Documents` does not exist | Apply the EF Core migrations to the database used by the API. |
| MRZ processing returns `Failed: InternalServerError` | Check the Python logs, the image's EXIF GPS tags, and geocoder availability. The failure occurred in `/photo-definition`. |
| Face comparison returns `500` | Check the AWS region, credentials, `rekognition:CompareFaces` permission, and the presence of a visible face in each image. |

```sh
docker compose --env-file OCR-Service-API/.env logs --tail=100 ocr-service-api ocr-service postgres
```

# Python OCR Service

A FastAPI service that extracts text from images with PaddleOCR and looks up the country associated with a photo's EXIF GPS coordinates. The [C# API](../README.md) uses these operations before parsing MRZ fields and storing document records.

See the root README.

The service write logs to `/logs/app.log`.

The image uses Python 3.12, PaddleOCR 3.7.0, PaddlePaddle 3.2.0, and a CPU build of PyTorch. Building the image requires access to the Python package indexes and the OpenAI CLIP GitHub repository.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `OCR_LANG` | `en` | Language passed to PaddleOCR during startup. |

## HTTP API

The service exposes [Swagger UI](http://localhost:8000/docs) and the [OpenAPI specification](http://localhost:8000/openapi.json).

### `GET /health`

```sh
curl -fsS http://localhost:8000/health
```

A `200 OK` response confirms that FastAPI started and PaddleOCR finished initializing. CLIP loading and geocoder availability are checked when `/photo-definition` runs.

```json
{"status":"ok"}
```

### `POST /ocr`

Upload an image in the `file` field of a `multipart/form-data` request.

```sh
curl -i http://localhost:8000/ocr \
  -F 'file=@synthetic-document.jpg'
```

The service writes the upload to a temporary file, verifies the image with Pillow, and runs PaddleOCR. It attempts to remove the temporary file after processing.

Example `200 OK` response.

```json
{
  "text": "SAMPLE\nDOCUMENT",
  "items": [
    {"text": "SAMPLE", "score": 0.98},
    {"text": "DOCUMENT", "score": 0.94}
  ],
  "summary_score": 0.96
}
```

| Field | Description |
| --- | --- |
| `text` | Recognized text fragments joined with newline characters. |
| `items` | Recognized fragments with their individual confidence scores. |
| `summary_score` | Arithmetic mean of the scores in `items`. |

If the image contains no recognized text, the service returns `{"text":"","items":[],"summary_score":0.0}`.

| Response | Meaning |
| --- | --- |
| `400 Bad Request` | The upload is empty, corrupt, or unreadable by Pillow. |
| `422 Unprocessable Entity` | The required `file` field is missing. |
| `500 Internal Server Error` | The service failed to prepare the file, run PaddleOCR, or parse its output. |

### `POST /photo-definition`

Upload a JPEG with test EXIF GPS tags in the `file` field of a `multipart/form-data` request.

```sh
curl -i http://localhost:8000/photo-definition \
  -F 'file=@synthetic-document-with-gps.jpg'
```

The service sends the coordinates to Nominatim for reverse geocoding. It then uses CLIP to score the image against two descriptions, a passport photo and an identity card photo, both with a visible MRZ. CLIP scores are printed to standard output. The HTTP response contains the country code from the geocoder.

```json
{"countryCode":"de"}
```

The country code describes the reported location of the photo. The value can be `null` if the geocoder returns an address without a country code. A missing `file` field produces `422 Unprocessable Entity`. Missing or incomplete GPS tags, a failed lookup, or unavailable CLIP weights can produce `500 Internal Server Error`.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Uvicorn stops before starting the app | Confirm that `/logs` exists and that the process can write to it. |
| `/ocr` returns `400` | Check that the file is non-empty and opens as an image. |
| `/photo-definition` returns `500` | Check the EXIF GPS tags and connectivity to the geocoder and CLIP weight source. |

## Logs and data handling

Application logs go to standard output and `/logs/app.log`. The `/ocr` handler logs recognized text and raw PaddleOCR results, so use synthetic images for development. The HTTP endpoints accept unauthenticated requests, and the service does not validate `X-Internal-Token`.

The `/photo-definition` handler sends EXIF coordinates to Nominatim. The public service limits traffic to one request per second and asks users to keep personal and confidential data out of requests. [Nominatim usage policy](https://operations.osmfoundation.org/policies/nominatim/)

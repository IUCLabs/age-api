# age-api

A simple REST API that calculates age breakdowns for configured people.

## Endpoints

### `GET /age`

Returns age breakdowns for all configured people.

### `GET /age/{name}`

Returns the age breakdown for a single person by name (case-insensitive).

### Response Format

```json
{
  "name": "alice",
  "dob": "1990-05-15",
  "birthtime": 642988800,
  "age": {
    "years": 36,
    "months": 433,
    "weeks": 1889,
    "days": 13222,
    "hours": 317328,
    "minutes": 19039680,
    "seconds": 1142380800
  }
}
```

## Configuration

People are defined in `config.yaml` with `birthtime` as a Unix timestamp:

```yaml
people:
  - name: alice
    birthtime: 642729600
  - name: bob
    birthtime: 501465600
```

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `CONFIG_PATH` | `config.yaml` | Path to the configuration file |
| `LISTEN_ADDR` | `:8080` | Address and port to listen on |

## Build

```sh
make build    # build binary to bin/age-api
make test     # run tests
make docker   # ko-build the release image into the local Docker daemon
```

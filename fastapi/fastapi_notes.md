# FastAPI notes

## What each part does

| Part | Purpose | Memory cue |
| --- | --- | --- |
| API | Defines software requests and responses. | An agreed way to ask. |
| Framework | Reusable structure for building software. | Ready-made skeleton. |
| FastAPI | Python framework for APIs. | Defines endpoints and behavior. |
| Starlette | Underlying web behavior. | Request/response machinery. |
| Pydantic | Structured data and validation, often with `BaseModel`. | Checks form fields. |
| Uvicorn | ASGI server running the app. | Listens for requests. |

FastAPI depends on Starlette and Pydantic. Install an ASGI server separately or use an installation option that includes one. Development reload restarts after code changes; it is not a production strategy. [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/)

## Data and documentation

- **Schema:** accepted/returned fields and types, like a bank form's structure.
- **OpenAPI:** standard description of an HTTP API's operations and schemas; not a requirement that every API use one design.
- **Swagger UI:** interactive documentation, normally at `/docs`, for inspecting and trying requests.
- Typing a browser URL normally sends GET. Test other methods through Swagger UI, Postman, or another HTTP client.

| Term | Meaning |
| --- | --- |
| Path parameter | URL-path value, such as `/items/42`. |
| Query parameter | Value after `?`, such as `?category=books`. Often filters results; not limited to updates or always optional. |
| Enum | Restricts a field to named allowed values. |
| Parsing | Converts incoming data into a usable form. |
| `Annotated` | Adds type metadata: `q: Annotated[str \| None, Query(max_length=50)] = None`. Here the default belongs outside `Query`. |
| Idempotent | Repeating the operation has the same intended effect as doing it once. PUT and DELETE have this property; responses may differ. |
| Slug | Readable URL identifier, such as `my-first-post`, not every fixed path segment. |
| Stateless | Each request carries its required context. Persistent application data can still be stored. |

**Remember:** define valid data, then test valid, invalid, missing, and boundary inputs. [Query validation](https://fastapi.tiangolo.com/tutorial/query-params-str-validations/)

## My Docker-to-EC2 flow

1. Use a Python base image and set `WORKDIR`.
2. Copy `requirements.txt`; run `pip install -r requirements.txt`. Dependencies first helps build caching.
3. Copy app files with `COPY . .`.
4. Document `8000` with `EXPOSE`; publish it with `docker run -p`.
5. Start with `CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]`.

`app:app` means the `app` object in `app.py`; change it to match the project. `pip freeze > requirements.txt` captures installed packages; review it for unrelated dependencies.

```sh
docker build -t fastapi-app .
docker run -d -p 8000:8000 fastapi-app
```

Test `http://localhost:8000/basics/items/42` if that route exists.

## GitHub Actions

**Memory flow:** code push → workflow → build image → push to registry → EC2 pulls image → container runs.

Workflows belong in `.github/workflows/`, not `.git/workflows/`. Set push/PR triggers, checkout, build setup, Docker Hub login using GitHub Secrets, then build/push steps.

Choose context, Dockerfile path, tag, runner OS, and target architecture. Runner OS and image architecture are different settings.

For this exercise, provision EC2 and install Docker separately. Future automated provisioning must deliberately manage existing infrastructure rather than create an instance on every push.

Deploy over SSH using host, username, and private-key secrets. On EC2: stop/remove the old app container, pull the image, run it with ports, inspect `docker ps` and logs, then test the public IP and endpoint. `aws configure` sets CLI credentials; SSH connects to the server.

## SSH keys

An SSH action can read private-key text from `EC2_SSH_KEY`. Review action versions rather than relying on a moving `@master` reference.

```sh
ssh-keygen -t rsa -b 4096 -f github-ec2-key
# github-ec2-key = private; github-ec2-key.pub = public
ssh -i your-ec2-key.pem ubuntu@your-ec2-public-ip
```

Using an existing authorized connection, add the new `.pub` content on EC2:

```sh
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
```

Creating a key locally does not grant EC2 access. If the original key is lost, use an existing access or recovery method to install the replacement public key.

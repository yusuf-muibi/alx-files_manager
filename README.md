# Files Manager

[![Coverage Status](https://coveralls.io/repos/github/yusuf-muibi/alx-files_manager/badge.svg?branch=main)](https://coveralls.io/github/yusuf-muibi/alx-files_manager?branch=main)

A file management REST API built with Node.js and Express. It supports user registration, token authentication, file and folder upload, publishing and unpublishing, image thumbnail generation in a background worker, and a welcome email sent through the Gmail API.

## How it works

+ **MongoDB** stores users and file metadata.
+ **Redis** stores authentication tokens, which expire after 24 hours.
+ **Bull** queues thumbnail generation and email jobs, which `worker.js` processes in the background.

## API

| Method | Path | Auth | Purpose |
|:-|:-|:-|:-|
| GET | `/status` | None | Reports whether Redis and MongoDB are reachable |
| GET | `/stats` | None | Number of users and files |
| POST | `/users` | None | Create a user |
| GET | `/connect` | Basic auth | Sign in and receive a token |
| GET | `/disconnect` | `X-Token` | Sign out |
| GET | `/users/me` | `X-Token` | Current user |
| POST | `/files` | `X-Token` | Upload a file, image or folder |
| GET | `/files` | `X-Token` | List files, paginated |
| GET | `/files/:id` | `X-Token` | Show one file |
| PUT | `/files/:id/publish` | `X-Token` | Make a file public |
| PUT | `/files/:id/unpublish` | `X-Token` | Make a file private |
| GET | `/files/:id/data` | None for public files | Download file content, optional `size` for thumbnails |

## Requirements

### Applications

+ Node.js
+ Yarn (the package manager/resource negotiator)

### APIs

+ A Google API should be created with at least an email sending scope and a valid URL (e.g.; `http://localhost:5000/`) should be one of the redirect URIs. The `credentials.json` file should be stored in the root directory of this project.

### Environment Variables

The required environment variables should be stored in a file named `.env` and each line should have the format `Name=Value`. The table below lists the environment variables that will be used by this server:

| Name | Required | Description |
|:-|:-|:-|
| GMAIL_SENDER | Yes | The email address of the account responsible for sending emails to users. |
| PORT | No (Default: `5000`)| The port the server should listen at. |
| DB_HOST | No (Default: `localhost`)| The database host. |
| DB_PORT | No (Default: `27017`)| The database port. |
| DB_DATABASE | No (Default: `files_manager`)| The database name. |
| FOLDER_PATH | No (Default: `/tmp/files_manager` (Linux, Mac OS X) & `%TEMP%/files_manager` (Windows)) | The local folder where files are saved. |

A ready to copy template is in `.env.example`.

## Installation

+ Clone this repository and switch to the cloned repository's directory.
+ Install the packages using `yarn install` or `npm install`.

## Usage

Start the Redis and MongoDB services on your system, then run the server with `yarn start-server` and, in a second terminal, the worker with `yarn start-worker`.

## Tests

+ Create a separate `.env` file for the tests named `.env.test` and store the value of the environment variables for the testing event in it.
+ Run `yarn test` or `npm run test` to execute the E2E tests.

## Documentation

The endpoint table above is the current reference. Generated OpenAPI documentation is a possible future addition.

## Credits

The code and tests in this repository were written by Bezaleel Olakunori and come from [B3zaleel/alx-files_manager](https://github.com/B3zaleel/alx-files_manager). This copy is kept by Yusuf Muibi.

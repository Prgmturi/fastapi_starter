# Changelog

## [0.9.4](https://github.com/Prgmturi/fastapi_starter/compare/v0.9.3...v0.9.4) (2026-12-01)


### Bug Fixes

* **deps:** bump fastapi from 0.162.0 to 0.165.0 ([#107](https://github.com/Prgmturi/fastapi_starter/issues/107)) ([ca90ced](https://github.com/Prgmturi/fastapi_starter/commit/ca90ceda9a5f8c2c846d7a1e15b45cdfd79fdbd8))
* **deps:** bump keycloak/keycloak ([#105](https://github.com/Prgmturi/fastapi_starter/issues/105)) ([86e135c](https://github.com/Prgmturi/fastapi_starter/commit/86e135c05cc0c9b19ae81dad80f84f82741214d9))
* **deps:** update sqlalchemy[asyncio] requirement ([#111](https://github.com/Prgmturi/fastapi_starter/issues/111)) ([fb2ad3b](https://github.com/Prgmturi/fastapi_starter/commit/fb2ad3b1b96fec0f7820b9f24bac875d44ecf316))

## [0.9.3](https://github.com/Prgmturi/fastapi_starter/compare/v0.9.2...v0.9.3) (2026-11-23)


### Bug Fixes

* **deps:** bump keycloak/keycloak ([#94](https://github.com/Prgmturi/fastapi_starter/issues/94)) ([213cc0d](https://github.com/Prgmturi/fastapi_starter/commit/213cc0d903539485005aa7e4b29be8bc8aa613f8))
* **deps:** bump opentelemetry-api from 1.45.1 to 1.45.2 ([#100](https://github.com/Prgmturi/fastapi_starter/issues/100)) ([97c0572](https://github.com/Prgmturi/fastapi_starter/commit/97c05728329a0de9d368df93d8cf422d625bf819))
* **deps:** bump pydantic from 2.12.5 to 2.14.3 ([#92](https://github.com/Prgmturi/fastapi_starter/issues/92)) ([b52a7a8](https://github.com/Prgmturi/fastapi_starter/commit/b52a7a88521d5afffcaf5266a7fe4172a960d0ac))
* **deps:** bump python in /docker in the base-image group ([#101](https://github.com/Prgmturi/fastapi_starter/issues/101)) ([d8ee9ef](https://github.com/Prgmturi/fastapi_starter/commit/d8ee9ef0593ff79c6ea05f5db582429290a219e7))
* **deps:** update sqlalchemy[asyncio] requirement ([#98](https://github.com/Prgmturi/fastapi_starter/issues/98)) ([869a8bd](https://github.com/Prgmturi/fastapi_starter/commit/869a8bdd405447addd6e62dccf433f9834a8debb))
* **deps:** update uvicorn[standard] requirement ([#93](https://github.com/Prgmturi/fastapi_starter/issues/93)) ([3e83c80](https://github.com/Prgmturi/fastapi_starter/commit/3e83c80bd65e53448049a52e0b7bf71234885e41))
* **docker:** upgrade Debian packages to fix high CVEs in the image scan ([#103](https://github.com/Prgmturi/fastapi_starter/issues/103)) ([6d34a14](https://github.com/Prgmturi/fastapi_starter/commit/6d34a14da26bdca60dd217b65306ad59ade4d415))

## [0.9.2](https://github.com/Prgmturi/fastapi_starter/compare/v0.9.1...v0.9.2) (2026-11-06)


### Bug Fixes

* **deps:** move the base image to the digest with the fix for apt ([#90](https://github.com/Prgmturi/fastapi_starter/issues/90)) ([c1263b9](https://github.com/Prgmturi/fastapi_starter/commit/c1263b9f8333f3d336e9a454530c7b05421c16b4))

## [0.9.1](https://github.com/Prgmturi/fastapi_starter/compare/v0.9.0...v0.9.1) (2026-11-04)


### Bug Fixes

* answer and log clearly when Postgres or Keycloak fail ([#87](https://github.com/Prgmturi/fastapi_starter/issues/87)) ([26b025d](https://github.com/Prgmturi/fastapi_starter/commit/26b025d5b44f8de2c4bcf13a62b56ba842191448))

## [0.9.0](https://github.com/Prgmturi/fastapi_starter/compare/v0.8.3...v0.9.0) (2026-11-03)


### ⚠ BREAKING CHANGES

* the settings are checked everywhere but development.
    - with APP_ENVIRONMENT=staging the app refuses to start while a development or example value is left, as production does.
    - staging and production refuse to start while SERVER_CORS_ORIGINS is unset or lists an origin on localhost or 127.0.0.1: list only the frontend's origins.
    - the image runs as production when APP_ENVIRONMENT is unset: set APP_ENVIRONMENT=development to run it as development, as compose.yaml does.
* RoleEnum.all_roles(), RoleEnum.staff_roles() and User.is_staff() are gone, and features/auth/schemas.py no longer re-exports TokenResponse: import it from core/auth/schemas.py. For the roles, list(RoleEnum) gives them all, and user.has_any_role([RoleEnum.SUPERADMIN, RoleEnum.ADMIN]) replaces is_staff().

### Features

* refuse development settings everywhere but development ([#86](https://github.com/Prgmturi/fastapi_starter/issues/86)) ([b36342c](https://github.com/Prgmturi/fastapi_starter/commit/b36342cdc15ea95c5bb024037118030714a92ecf))


### Code Refactoring

* check the architecture rules, and drop the code nothing uses ([#84](https://github.com/Prgmturi/fastapi_starter/issues/84)) ([abc1f8d](https://github.com/Prgmturi/fastapi_starter/commit/abc1f8d3483ceabaed15a7adf9399dddc02bad7a))

## [0.8.3](https://github.com/Prgmturi/fastapi_starter/compare/v0.8.2...v0.8.3) (2026-11-02)


### Bug Fixes

* **deps:** bump keycloak/keycloak ([#70](https://github.com/Prgmturi/fastapi_starter/issues/70)) ([0a16177](https://github.com/Prgmturi/fastapi_starter/commit/0a16177ef36ba9a6780afc689e588c9767ac46ba))
* **deps:** bump pydantic-settings from 2.14.2 to 2.16.2 ([#76](https://github.com/Prgmturi/fastapi_starter/issues/76)) ([7332481](https://github.com/Prgmturi/fastapi_starter/commit/7332481311ddcacedf7f44f7a6cef8e3ea80b532))

## [0.8.2](https://github.com/Prgmturi/fastapi_starter/compare/v0.8.1...v0.8.2) (2026-11-02)


### Bug Fixes

* **deps:** bump python in /docker in the base-image group ([#71](https://github.com/Prgmturi/fastapi_starter/issues/71)) ([d6a72e6](https://github.com/Prgmturi/fastapi_starter/commit/d6a72e6582b76a5803e331813d080c3461c3d562))

## [0.8.1](https://github.com/Prgmturi/fastapi_starter/compare/v0.8.0...v0.8.1) (2026-10-28)


### Bug Fixes

* **deps:** bump alembic from 1.18.3 to 1.20.1 ([#66](https://github.com/Prgmturi/fastapi_starter/issues/66)) ([bf7d0f4](https://github.com/Prgmturi/fastapi_starter/commit/bf7d0f49f9e6595a6cbd4fc128798c183fc2e486))
* **deps:** bump asyncpg from 0.31.0 to 0.32.0 ([#64](https://github.com/Prgmturi/fastapi_starter/issues/64)) ([36f2af4](https://github.com/Prgmturi/fastapi_starter/commit/36f2af4e7d6fbfedb7fdfa8af18d327d62174b5b))
* **deps:** bump fastapi from 0.161.1 to 0.162.0 ([#68](https://github.com/Prgmturi/fastapi_starter/issues/68)) ([6bdb06e](https://github.com/Prgmturi/fastapi_starter/commit/6bdb06e0efe4b4306e8b31660d23d219aea8e54b))
* **deps:** bump structlog from 25.5.0 to 26.1.0 ([#67](https://github.com/Prgmturi/fastapi_starter/issues/67)) ([e602f3a](https://github.com/Prgmturi/fastapi_starter/commit/e602f3a04b2ab92b9d28b418088a65b52883d781))

## [0.8.0](https://github.com/Prgmturi/fastapi_starter/compare/v0.7.2...v0.8.0) (2026-10-28)


### ⚠ BREAKING CHANGES

* the refresh cookie settings and some modules have new names.
    - KEYCLOAK_COOKIE_NAME, KEYCLOAK_COOKIE_SECURE, KEYCLOAK_COOKIE_SAMESITE and KEYCLOAK_COOKIE_PATH are now AUTH_COOKIE_*: the app refuses to start while an old name is set, and names the new one.
    - setup.py is now bootstrap.py, and the Keycloak adapters moved from core/auth/ and features/auth/ to adapters/keycloak/.

### Features

* add the notes example, move the Keycloak adapters and rename the cookie settings ([#61](https://github.com/Prgmturi/fastapi_starter/issues/61)) ([24d4b5a](https://github.com/Prgmturi/fastapi_starter/commit/24d4b5a0d059969912544e1357816f43d3d82972))
* **database:** alembic/env.py finds the models of every feature by itself ([24d4b5a](https://github.com/Prgmturi/fastapi_starter/commit/24d4b5a0d059969912544e1357816f43d3d82972))


### Bug Fixes

* **build:** .python-version pins the Python of development and CI ([24d4b5a](https://github.com/Prgmturi/fastapi_starter/commit/24d4b5a0d059969912544e1357816f43d3d82972))
* **config:** settings errors no longer show the values of .env ([24d4b5a](https://github.com/Prgmturi/fastapi_starter/commit/24d4b5a0d059969912544e1357816f43d3d82972))

## [0.7.2](https://github.com/Prgmturi/fastapi_starter/compare/v0.7.1...v0.7.2) (2026-10-26)


### Bug Fixes

* **deps:** bump fastapi from 0.136.3 to 0.161.1 ([#54](https://github.com/Prgmturi/fastapi_starter/issues/54)) ([738a717](https://github.com/Prgmturi/fastapi_starter/commit/738a7176cbb7c08be6f79637239adeb074114a57))
* **deps:** bump sqlalchemy from 2.0.46 to 2.1.6 ([#53](https://github.com/Prgmturi/fastapi_starter/issues/53)) ([5b76376](https://github.com/Prgmturi/fastapi_starter/commit/5b7637685d207658dd8aecbce531fb89d947b2f4))

## [0.7.1](https://github.com/Prgmturi/fastapi_starter/compare/v0.7.0...v0.7.1) (2026-10-26)


### Bug Fixes

* **deps:** bump keycloak/keycloak ([#50](https://github.com/Prgmturi/fastapi_starter/issues/50)) ([8f680d1](https://github.com/Prgmturi/fastapi_starter/commit/8f680d104a28659eb0930231958bf28566be2c7b))
* **deps:** update pyjwt[crypto] requirement from &gt;=2.11.0 to &gt;=2.15.1 ([#52](https://github.com/Prgmturi/fastapi_starter/issues/52)) ([b59f4d4](https://github.com/Prgmturi/fastapi_starter/commit/b59f4d4a260b7d925246b529975e1d9fbb4a3437))

## [0.7.0](https://github.com/Prgmturi/fastapi_starter/compare/v0.6.1...v0.7.0) (2026-10-26)


### ⚠ BREAKING CHANGES

* the stack starts from compose.yaml, and the image from the SERVER_* settings.
    - docker/docker-compose.yaml, infra/docker-compose.yml and their .env.example files are gone: compose.yaml at the root replaces them, with volumes of its own.
    - the image reads SERVER_FORWARDED_ALLOW_IPS instead of FORWARDED_ALLOW_IPS, and takes its options from the SERVER_* variables: arguments after the image name, such as --port, now replace the command.

### Features

* run the whole stack with docker compose and publish the image of every release ([#48](https://github.com/Prgmturi/fastapi_starter/issues/48)) ([50cc6f9](https://github.com/Prgmturi/fastapi_starter/commit/50cc6f91dac18e300c0f693acadf167d3d151d4c))

## [0.6.1](https://github.com/Prgmturi/fastapi_starter/compare/v0.6.0...v0.6.1) (2026-10-25)


### Features

* write every log line as JSON and tie it to the proxy's request id ([#46](https://github.com/Prgmturi/fastapi_starter/issues/46)) ([649cfa6](https://github.com/Prgmturi/fastapi_starter/commit/649cfa68f07bc72e9180d026838d055f04f903bc))

## [0.6.0](https://github.com/Prgmturi/fastapi_starter/compare/v0.5.0...v0.6.0) (2026-10-24)


### ⚠ BREAKING CHANGES

* BaseRepository.get_all() is replaced by get_page(), and DatabaseManager.get_session() is removed.

### Features

* harden the database lifecycle and check migrations in CI ([#42](https://github.com/Prgmturi/fastapi_starter/issues/42)) ([9fac5ee](https://github.com/Prgmturi/fastapi_starter/commit/9fac5ee4f4960c68b4710484bfbadfc932dcba65))

## [0.5.0](https://github.com/Prgmturi/fastapi_starter/compare/v0.4.0...v0.5.0) (2026-10-20)


### ⚠ BREAKING CHANGES

* refuse development values in production and add a public Keycloak URL ([#38](https://github.com/Prgmturi/fastapi_starter/issues/38))

### Features

* refuse development values in production and add a public Keycloak URL ([#38](https://github.com/Prgmturi/fastapi_starter/issues/38)) ([4ece56a](https://github.com/Prgmturi/fastapi_starter/commit/4ece56a492d229cbcc17c584dbf0f5d5aacb2ada))

## [0.4.0](https://github.com/Prgmturi/fastapi_starter/compare/v0.3.0...v0.4.0) (2026-10-17)


### ⚠ BREAKING CHANGES

* error bodies change shape. Clients read status, title and detail instead of message/details or detail.

### Features

* send every error as RFC 9457 and harden the HTTP contract ([#35](https://github.com/Prgmturi/fastapi_starter/issues/35)) ([66f534e](https://github.com/Prgmturi/fastapi_starter/commit/66f534e2d4a6967301df90945015ce6d193b5cc0))

## [0.3.0](https://github.com/Prgmturi/fastapi_starter/compare/v0.2.0...v0.3.0) (2026-10-16)


### ⚠ BREAKING CHANGES

* fastapi_starter.main no longer exposes `app`. Start the server with `uvicorn fastapi_starter.main:create_app --factory`.

### Bug Fixes

* prevent lost writes, reject foreign tokens, survive Keycloak outages ([#34](https://github.com/Prgmturi/fastapi_starter/issues/34)) ([fc81e6b](https://github.com/Prgmturi/fastapi_starter/commit/fc81e6b008853d7ef8c17c8490c558c02680a206))


### Code Refactoring

* build the app in create_app(settings) and make tests hermetic ([#32](https://github.com/Prgmturi/fastapi_starter/issues/32)) ([c50cd26](https://github.com/Prgmturi/fastapi_starter/commit/c50cd268a90b9a4c6b7eee78cee1523cc928c30a))

## [0.2.0](https://github.com/Prgmturi/fastapi_starter/compare/v0.1.0...v0.2.0) (2026-10-09)


### Features

* enhance Docker support and environment configuration ([#25](https://github.com/Prgmturi/fastapi_starter/issues/25)) ([8da4515](https://github.com/Prgmturi/fastapi_starter/commit/8da45152c706e711d4510884c0327fb55cc6cbff))

## 0.1.0 (2026-04-26)


### Features

* add MIT License ([c677f0d](https://github.com/Prgmturi/fastapi_starter/commit/c677f0de92260dbbb345aa76adb501c9ad28a0d2))
* initial release ([db8b328](https://github.com/Prgmturi/fastapi_starter/commit/db8b328e148696fd61738b8d3b568185fbf3001d))


### Bug Fixes

* **ci:** target master branch and silence ESM warning ([#13](https://github.com/Prgmturi/fastapi_starter/issues/13)) ([ac95d3d](https://github.com/Prgmturi/fastapi_starter/commit/ac95d3df9af672419e34f4f28407b9f6a559cc87))
* correct license badge URL in README.md ([8d23eee](https://github.com/Prgmturi/fastapi_starter/commit/8d23eee3210fe4aa029ef070dc25bef5166499ca))

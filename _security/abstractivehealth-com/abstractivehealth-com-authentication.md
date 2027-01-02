---
anonymous_access: false
api_key_in: []
api_specs:
- filename: abstractivehealth-com-care-notifications-api-openapi.yml
  format: yaml
  label: Abstractive Health Care Notifications API
  slug: abstractivehealth-com-care-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-care-notifications-api-openapi.yml
- filename: abstractivehealth-com-get-token-api-openapi.yml
  format: yaml
  label: Abstractive Health Get Token API
  slug: abstractivehealth-com-get-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-get-token-api-openapi.yml
- filename: abstractivehealth-com-job-status-api-openapi.yml
  format: yaml
  label: Abstractive Health Job Status API
  slug: abstractivehealth-com-job-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-job-status-api-openapi.yml
- filename: abstractivehealth-com-push-document-api-openapi.yml
  format: yaml
  label: Abstractive Health Push Document API
  slug: abstractivehealth-com-push-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-push-document-api-openapi.yml
- filename: abstractivehealth-com-question-answering-api-openapi.yml
  format: yaml
  label: Abstractive Health Question Answering API
  slug: abstractivehealth-com-question-answering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-question-answering-api-openapi.yml
- filename: abstractivehealth-com-request-summary-api-openapi.yml
  format: yaml
  label: Abstractive Health Request Summary API
  slug: abstractivehealth-com-request-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-request-summary-api-openapi.yml
- filename: abstractivehealth-com-retrieve-patient-docs-api-openapi.yml
  format: yaml
  label: Abstractive Health Retrieve Patient Docs API
  slug: abstractivehealth-com-retrieve-patient-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-retrieve-patient-docs-api-openapi.yml
- filename: abstractivehealth-com-retrieve-summary-api-openapi.yml
  format: yaml
  label: Abstractive Health Retrieve Summary API
  slug: abstractivehealth-com-retrieve-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-retrieve-summary-api-openapi.yml
- filename: abstractivehealth-com-search-patient-api-openapi.yml
  format: yaml
  label: Abstractive Health Search Patient API
  slug: abstractivehealth-com-search-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-search-patient-api-openapi.yml
- filename: abstractivehealth-com-upload-patient-docs-api-openapi.yml
  format: yaml
  label: Abstractive Health Upload Patient Docs API
  slug: abstractivehealth-com-upload-patient-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-upload-patient-docs-api-openapi.yml
auth_types:
- other
description: Credentials are exchanged at POST /get-token (user_api_email, username_api, user_api_password in a JSON body) for an access token. The token is then sent with user_api_email on every call -- in the JSON request body for POST endpoints and as the token and user_api_email query parameters on the GET variants. It is not sent as an Authorization header. An API key is generated in the web app under Account -> API Access.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Abstractive Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Abstractive Health secures its APIs with other across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Abstractive Health
provider_slug: abstractivehealth-com
scheme_count: 1
schemes:
- errors: /get-token returns HTTP 400 for invalid requests or rejected credentials, 429 for too many login attempts, and 500 for internal errors.
  evidence: Authenticates user credentials and returns an access token
  how_to_obtain: Sign up at https://app.abstractive.ai/sign-up, generate an API key under Account -> API Access, then POST user_api_email, username_api and user_api_password to /get-token.
  location: body or query
  name: get-token
  parameters:
  - user_api_email
  - token
  token_url: https://api.abstractive.ai/get-token
  type: other
slug: abstractivehealth-com-authentication
source_filename: abstractivehealth-com-authentication.yml
source_heading: Authentication Profile
source_url: https://resources.abstractivehealth.com/api-documentation/reference-docs
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://resources.abstractivehealth.com/api-documentation/reference-docs\nsources:\n- https://resources.abstractivehealth.com/api-documentation/reference-docs\n- https://docs.abstractivehealth.com/definitions/patientsearch.yml\n- https://resources.abstractivehealth.com/api-documentation/getting-started\ndescription: Credentials are exchanged at POST /get-token (user_api_email, username_api, user_api_password in a JSON body) for an access token. The token is then sent with user_api_email on every call -- in the JSON request body for POST endpoints and as the token and user_api_email query parameters on the GET variants. It is not sent as an Authorization header. An API key is generated in the web app under Account -> API Access.\nschemes:\n- type: other\n  name: get-token\n  location: body or query\n  token_url: https://api.abstractive.ai/get-token\n  parameters:\n  - user_api_email\n  - token\n  evidence: Authenticates user\
  \ credentials and returns an access token\n  how_to_obtain: Sign up at https://app.abstractive.ai/sign-up, generate an API key under Account -> API Access, then POST user_api_email, username_api and user_api_password to /get-token.\n  errors: /get-token returns HTTP 400 for invalid requests or rejected credentials, 429 for too many login attempts, and 500 for internal errors.\nmfa: The web app supports two-factor authentication (MFA) for user accounts (FAQ).\ndocs: https://resources.abstractivehealth.com/api-documentation/reference-docs\n"
source_yaml_url: https://artifacts.apis.io/abstractivehealth-com/authentication/abstractivehealth-com-authentication.yml
summary_line: other · 1 scheme
tags:
- Company
- Healthcare
- Health Information Exchange
- Medical Records
- Clinical AI
- AI Summarization
- FHIR
- Carequality
---

---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: azure-file-storage-azure-file-storage-api-openapi.yml
  format: yaml
  label: Azure Files Azure File Storage API
  slug: azure-file-storage-azure-file-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-file-storage/openapi/azure-file-storage-azure-file-storage-api-openapi.yml
- filename: azure-file-storage-account-api-openapi.yml
  format: yaml
  label: Azure Files Account API
  slug: azure-file-storage-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-file-storage/openapi/azure-file-storage-account-api-openapi.yml
- filename: azure-file-storage-directories-api-openapi.yml
  format: yaml
  label: Azure Files Directories API
  slug: azure-file-storage-directories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-file-storage/openapi/azure-file-storage-directories-api-openapi.yml
- filename: azure-file-storage-directory-api-openapi.yml
  format: yaml
  label: Azure Files Directory API
  slug: azure-file-storage-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-file-storage/openapi/azure-file-storage-directory-api-openapi.yml
- filename: azure-file-storage-file-api-openapi.yml
  format: yaml
  label: Azure Files File API
  slug: azure-file-storage-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-file-storage/openapi/azure-file-storage-file-api-openapi.yml
- filename: azure-file-storage-files-api-openapi.yml
  format: yaml
  label: Azure Files Files API
  slug: azure-file-storage-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-file-storage/openapi/azure-file-storage-files-api-openapi.yml
- filename: azure-file-storage-service-api-openapi.yml
  format: yaml
  label: Azure Files Service API
  slug: azure-file-storage-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-file-storage/openapi/azure-file-storage-service-api-openapi.yml
- filename: azure-file-storage-share-api-openapi.yml
  format: yaml
  label: Azure Files Share API
  slug: azure-file-storage-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-file-storage/openapi/azure-file-storage-share-api-openapi.yml
- filename: azure-file-storage-shares-api-openapi.yml
  format: yaml
  label: Azure Files Shares API
  slug: azure-file-storage-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-file-storage/openapi/azure-file-storage-shares-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Azure Files Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Azure Files secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Azure Files
provider_slug: azure-file-storage
scheme_count: 2
schemes:
- description: 'Shared Key authorization header in the form `SharedKey {account}:{signature}`,

    where signature is an HMAC-SHA256 of the canonicalized request.

    See https://learn.microsoft.com/en-us/rest/api/storageservices/authorize-with-shared-key'
  in: header
  name: sharedKey
  parameter: Authorization
  sources:
  - openapi/_superseded/azure-file-storage-account-api-openapi.yml
  - openapi/_superseded/azure-file-storage-directories-api-openapi.yml
  - openapi/_superseded/azure-file-storage-files-api-openapi.yml
  - openapi/azure-file-storage-openapi.yml
  - openapi/_superseded/azure-file-storage-shares-api-openapi.yml
  type: apiKey
- description: Microsoft Entra ID OAuth 2.0 bearer token
  flows:
  - flow: clientCredentials
    scopes: 1
    tokenUrl: https://login.microsoftonline.com/common/oauth2/v2.0/token
  name: entra
  sources:
  - openapi/_superseded/azure-file-storage-account-api-openapi.yml
  - openapi/_superseded/azure-file-storage-directories-api-openapi.yml
  - openapi/_superseded/azure-file-storage-files-api-openapi.yml
  - openapi/_superseded/azure-file-storage-shares-api-openapi.yml
  type: oauth2
slug: azure-file-storage-authentication
source_filename: azure-file-storage-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-05'\nmethod: derived\nsource: openapi/_superseded/azure-file-storage-account-api-openapi.yml, openapi/_superseded/azure-file-storage-directories-api-openapi.yml,\n  openapi/_superseded/azure-file-storage-files-api-openapi.yml, openapi/azure-file-storage-openapi.yml,\n  openapi/_superseded/azure-file-storage-shares-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: sharedKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: |-\n    Shared Key authorization header in the form `SharedKey {account}:{signature}`,\n    where signature is an HMAC-SHA256 of the canonicalized request.\n    See https://learn.microsoft.com/en-us/rest/api/storageservices/authorize-with-shared-key\n  sources:\n  - openapi/_superseded/azure-file-storage-account-api-openapi.yml\n  - openapi/_superseded/azure-file-storage-directories-api-openapi.yml\n  - openapi/_superseded/azure-file-storage-files-api-openapi.yml\n\
  \  - openapi/azure-file-storage-openapi.yml\n  - openapi/_superseded/azure-file-storage-shares-api-openapi.yml\n- name: entra\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://login.microsoftonline.com/common/oauth2/v2.0/token\n    scopes: 1\n  description: Microsoft Entra ID OAuth 2.0 bearer token\n  sources:\n  - openapi/_superseded/azure-file-storage-account-api-openapi.yml\n  - openapi/_superseded/azure-file-storage-directories-api-openapi.yml\n  - openapi/_superseded/azure-file-storage-files-api-openapi.yml\n  - openapi/_superseded/azure-file-storage-shares-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/azure-file-storage/authentication/azure-file-storage-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Storage
- File Storage
- File Shares
- NFS
- Cloud
- Microsoft Azure
- Server Message Block
---

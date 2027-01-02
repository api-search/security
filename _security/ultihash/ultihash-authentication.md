---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ultihash-openapi-generated.yml
  format: yaml
  label: UltiHash API
  slug: ultihash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultihash/openapi/_ae-authored/ultihash-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: UltiHash Authentication
name_suffix: Authentication
oauth_flows: []
overview: UltiHash declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: UltiHash
provider_slug: ultihash
scheme_count: 3
schemes:
- description: '"Any access to UltiHash cluster is authenticated using AWS Signature Version 4. This requires you to set an access key and a secret key for request authentication." Keys are created per user via the IAM-compatible CreateAccessKey call; a root user is created at first deployment and stored as a Kubernetes secret (<release-name>-super-user-credentials).'
  name: aws-sigv4
  scheme: AWS4-HMAC-SHA256
  type: http
- description: Time-limited pre-signed URLs carry authentication in the query string, granting temporary upload/download without keys.
  docs: https://docs.ultihash.io/operations/set-up-pre-signed-urls.md
  in: query
  name: presigned-url
  type: apiKey
- description: A vector-database example adds the UltiHash license to each S3 request via a UH_LICENSE_STRING header (registered on boto3 before-sign). Not described as a general requirement elsewhere.
  docs: https://docs.ultihash.io/operations/prebuilt-connections/vector-databases.md
  header: UH_LICENSE_STRING
  in: header
  name: license-header
  type: apiKey
slug: ultihash-authentication
source_filename: ultihash-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.ultihash.io/administration/8.-user-and-policy-management.md\ndocs: https://docs.ultihash.io/administration/8.-user-and-policy-management.md\nschemes:\n- name: aws-sigv4\n  type: http\n  scheme: AWS4-HMAC-SHA256\n  description: '\"Any access to UltiHash cluster is authenticated using AWS Signature Version 4. This requires you\n    to set an access key and a secret key for request authentication.\" Keys are created per user via the IAM-compatible\n    CreateAccessKey call; a root user is created at first deployment and stored as a Kubernetes secret (<release-name>-super-user-credentials).'\n- name: presigned-url\n  type: apiKey\n  in: query\n  description: Time-limited pre-signed URLs carry authentication in the query string, granting temporary upload/download\n    without keys.\n  docs: https://docs.ultihash.io/operations/set-up-pre-signed-urls.md\n- name: license-header\n  type: apiKey\n  in: header\n  header:\
  \ UH_LICENSE_STRING\n  description: A vector-database example adds the UltiHash license to each S3 request via a UH_LICENSE_STRING header\n    (registered on boto3 before-sign). Not described as a general requirement elsewhere.\n  docs: https://docs.ultihash.io/operations/prebuilt-connections/vector-databases.md\nauthorization: 'Default-deny: \"By default, all requests to the cluster are rejected.\" Access is granted by IAM-style\n  user policies and S3 bucket policies (PutUserPolicy, PutBucketPolicy). Root user requests bypass policy checks.'\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/ultihash/authentication/ultihash-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Object Storage
- S3 Compatible
- Artificial Intelligence
- Data Lakehouse
- Deduplication
- Storage
- Self-Hosted
---

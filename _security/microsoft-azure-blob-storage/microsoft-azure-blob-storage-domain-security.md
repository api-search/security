---
api_specs:
- filename: microsoft-azure-blob-storage-azure-storage-blob-service-api-openapi.yml
  format: yaml
  label: Azure Blob Storage Azure Storage Blob Service API
  slug: microsoft-azure-blob-storage-azure-storage-blob-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-blob-storage/openapi/microsoft-azure-blob-storage-azure-storage-blob-service-api-openapi.yml
- filename: microsoft-azure-blob-storage-append-blobs-api-openapi.yml
  format: yaml
  label: Azure Blob Storage Append Blobs API
  slug: microsoft-azure-blob-storage-append-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-blob-storage/openapi/microsoft-azure-blob-storage-append-blobs-api-openapi.yml
- filename: microsoft-azure-blob-storage-azure-blob-storage-rest-api-api-openapi.yml
  format: yaml
  label: Azure Blob Storage Azure Blob Storage REST API
  slug: microsoft-azure-blob-storage-azure-blob-storage-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-blob-storage/openapi/microsoft-azure-blob-storage-azure-blob-storage-rest-api-api-openapi.yml
- filename: microsoft-azure-blob-storage-blobs-api-openapi.yml
  format: yaml
  label: Azure Blob Storage Blobs API
  slug: microsoft-azure-blob-storage-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-blob-storage/openapi/microsoft-azure-blob-storage-blobs-api-openapi.yml
- filename: microsoft-azure-blob-storage-block-blobs-api-openapi.yml
  format: yaml
  label: Azure Blob Storage Block Blobs API
  slug: microsoft-azure-blob-storage-block-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-blob-storage/openapi/microsoft-azure-blob-storage-block-blobs-api-openapi.yml
- filename: microsoft-azure-blob-storage-containers-api-openapi.yml
  format: yaml
  label: Azure Blob Storage Containers API
  slug: microsoft-azure-blob-storage-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-blob-storage/openapi/microsoft-azure-blob-storage-containers-api-openapi.yml
- filename: microsoft-azure-blob-storage-page-blobs-api-openapi.yml
  format: yaml
  label: Azure Blob Storage Page Blobs API
  slug: microsoft-azure-blob-storage-page-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-blob-storage/openapi/microsoft-azure-blob-storage-page-blobs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azure.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Mar  8 17:01:23 2027 GMT
  host: portal.azure.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 19:05:38 2027 GMT
  host: azure.microsoft.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Azure Blob Storage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Azure Blob Storage, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Azure Blob Storage
provider_slug: microsoft-azure-blob-storage
slug: microsoft-azure-blob-storage-domain-security
source_filename: microsoft-azure-blob-storage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portal.azure.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:01:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: azure.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 19:05:38 2027 GMT\n  hsts: null\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: azure.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n \
  \   checked: '2026-12-17'\n    published: false\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-blob-storage/security/microsoft-azure-blob-storage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Microsoft Azure
- Blobs
- Cloud Storage
- Microsoft
- Object Storage
- Storage
---

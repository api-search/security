---
api_specs:
- filename: microsoft-azure-queue-storage-azure-queue-storage-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Azure Queue Storage API
  slug: microsoft-azure-queue-storage-azure-queue-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-azure-queue-storage-api-openapi.yml
- filename: microsoft-azure-queue-storage-messages-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Messages API
  slug: microsoft-azure-queue-storage-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-messages-api-openapi.yml
- filename: microsoft-azure-queue-storage-message-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Message API
  slug: microsoft-azure-queue-storage-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-message-api-openapi.yml
- filename: microsoft-azure-queue-storage-messageid-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Message ID API
  slug: microsoft-azure-queue-storage-messageid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-messageid-api-openapi.yml
- filename: microsoft-azure-queue-storage-queue-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Queue API
  slug: microsoft-azure-queue-storage-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-queue-api-openapi.yml
- filename: microsoft-azure-queue-storage-queues-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Queues API
  slug: microsoft-azure-queue-storage-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-queues-api-openapi.yml
- filename: microsoft-azure-queue-storage-service-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Service API
  slug: microsoft-azure-queue-storage-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-service-api-openapi.yml
description: ''
domains:
- caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dnssec: false
  domain: microsoft.com
  spf: true
- caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dnssec: false
  domain: azure.com
  spf: true
hosts:
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 21 18:52:15 2027 GMT
  host: portal.azure.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Azure Queue Storage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Azure Queue Storage, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Azure Queue Storage
provider_slug: microsoft-azure-queue-storage
slug: microsoft-azure-queue-storage-domain-security
source_filename: microsoft-azure-queue-storage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: portal.azure.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 18:52:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: learn.microsoft.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n- domain: azure.com\n  dnssec: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-queue-storage/security/microsoft-azure-queue-storage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Asynchronous Processing
- Cloud Storage
- Messaging
- Queues
- Storage
---

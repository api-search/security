---
api_specs:
- filename: dapr-actors-api-openapi.yml
  format: yaml
  label: Dapr Actors API
  slug: dapr-actors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-actors-api-openapi.yml
- filename: dapr-bindings-api-openapi.yml
  format: yaml
  label: Dapr Bindings API
  slug: dapr-bindings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-bindings-api-openapi.yml
- filename: dapr-configuration-api-openapi.yml
  format: yaml
  label: Dapr Configuration API
  slug: dapr-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-configuration-api-openapi.yml
- filename: dapr-cryptography-api-openapi.yml
  format: yaml
  label: Dapr Cryptography API
  slug: dapr-cryptography-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-cryptography-api-openapi.yml
- filename: dapr-distributedlock-api-openapi.yml
  format: yaml
  label: Dapr DistributedLock API
  slug: dapr-distributedlock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-distributedlock-api-openapi.yml
- filename: dapr-health-api-openapi.yml
  format: yaml
  label: Dapr Health API
  slug: dapr-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-health-api-openapi.yml
- filename: dapr-jobs-api-openapi.yml
  format: yaml
  label: Dapr Jobs API
  slug: dapr-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-jobs-api-openapi.yml
- filename: dapr-metadata-api-openapi.yml
  format: yaml
  label: Dapr Metadata API
  slug: dapr-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-metadata-api-openapi.yml
- filename: dapr-pubsub-api-openapi.yml
  format: yaml
  label: Dapr PubSub API
  slug: dapr-pubsub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-pubsub-api-openapi.yml
- filename: dapr-secrets-api-openapi.yml
  format: yaml
  label: Dapr Secrets API
  slug: dapr-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-secrets-api-openapi.yml
- filename: dapr-state-api-openapi.yml
  format: yaml
  label: Dapr State API
  slug: dapr-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-state-api-openapi.yml
- filename: dapr-workflow-api-openapi.yml
  format: yaml
  label: Dapr Workflow API
  slug: dapr-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-workflow-api-openapi.yml
- filename: dapr-service-invocation-api-openapi.yml
  format: yaml
  label: Dapr Service Invocation API
  slug: dapr-service-invocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dapr/openapi/dapr-service-invocation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dapr.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 19 03:53:52 2027 GMT
  host: dapr.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 23:59:59 2027 GMT
  host: docs.dapr.io
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dapr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dapr, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dapr
provider_slug: dapr
slug: dapr-domain-security
source_filename: dapr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dapr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 03:53:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.dapr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: dapr.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dapr/security/dapr-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Dapr
- Distributed Systems
- Microservices
- Platform
- Pub/Sub
- State Management
- Workflows
---

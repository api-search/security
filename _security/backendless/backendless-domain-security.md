---
api_specs:
- filename: backendless-cache-api-openapi.yml
  format: yaml
  label: Backendless Cache API
  slug: backendless-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backendless/openapi/backendless-cache-api-openapi.yml
- filename: backendless-cloudcode-api-openapi.yml
  format: yaml
  label: Backendless CloudCode API
  slug: backendless-cloudcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backendless/openapi/backendless-cloudcode-api-openapi.yml
- filename: backendless-counters-api-openapi.yml
  format: yaml
  label: Backendless Counters API
  slug: backendless-counters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backendless/openapi/backendless-counters-api-openapi.yml
- filename: backendless-data-api-openapi.yml
  format: yaml
  label: Backendless Data API
  slug: backendless-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backendless/openapi/backendless-data-api-openapi.yml
- filename: backendless-files-api-openapi.yml
  format: yaml
  label: Backendless Files API
  slug: backendless-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backendless/openapi/backendless-files-api-openapi.yml
- filename: backendless-geo-api-openapi.yml
  format: yaml
  label: Backendless Geo API
  slug: backendless-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backendless/openapi/backendless-geo-api-openapi.yml
- filename: backendless-messaging-api-openapi.yml
  format: yaml
  label: Backendless Messaging API
  slug: backendless-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backendless/openapi/backendless-messaging-api-openapi.yml
- filename: backendless-users-api-openapi.yml
  format: yaml
  label: Backendless Users API
  slug: backendless-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backendless/openapi/backendless-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "sectigo.com"
  - 128 issuewild "sectigo.com"
  - 128 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: backendless.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Jan 23 23:37:51 2027 GMT
  host: backendless.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Backendless Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Backendless, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Backendless
provider_slug: backendless
slug: backendless-domain-security
source_filename: backendless-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: backendless.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:37:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: backendless.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"sectigo.com\"\n  - 128 issuewild \"sectigo.com\"\n  - 128 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/backendless/security/backendless-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Backend-as-a-Service
- Visual Development
- Low-Code
- Database
- Real-Time
---

---
api_specs:
- filename: tallio-dev-connections-api-openapi.yml
  format: yaml
  label: Tallio Connections API
  slug: tallio-dev-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-connections-api-openapi.yml
- filename: tallio-dev-documents-api-openapi.yml
  format: yaml
  label: Tallio Documents API
  slug: tallio-dev-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-documents-api-openapi.yml
- filename: tallio-dev-events-api-openapi.yml
  format: yaml
  label: Tallio Events API
  slug: tallio-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-events-api-openapi.yml
- filename: tallio-dev-keys-api-openapi.yml
  format: yaml
  label: Tallio Keys API
  slug: tallio-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-keys-api-openapi.yml
- filename: tallio-dev-logs-api-openapi.yml
  format: yaml
  label: Tallio Logs API
  slug: tallio-dev-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-logs-api-openapi.yml
- filename: tallio-dev-lookups-api-openapi.yml
  format: yaml
  label: Tallio Lookups API
  slug: tallio-dev-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-lookups-api-openapi.yml
- filename: tallio-dev-merchants-api-openapi.yml
  format: yaml
  label: Tallio Merchants API
  slug: tallio-dev-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-merchants-api-openapi.yml
- filename: tallio-dev-meta-api-openapi.yml
  format: yaml
  label: Tallio Meta API
  slug: tallio-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-meta-api-openapi.yml
- filename: tallio-dev-privacy-api-openapi.yml
  format: yaml
  label: Tallio Privacy API
  slug: tallio-dev-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-privacy-api-openapi.yml
- filename: tallio-dev-stores-api-openapi.yml
  format: yaml
  label: Tallio Stores API
  slug: tallio-dev-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-stores-api-openapi.yml
- filename: tallio-dev-webhooks-api-openapi.yml
  format: yaml
  label: Tallio Webhooks API
  slug: tallio-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tallio.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 01:59:08 2027 GMT
  host: tallio.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tallio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tallio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tallio
provider_slug: tallio-dev
slug: tallio-dev-domain-security
source_filename: tallio-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tallio.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 01:59:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tallio.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tallio-dev/security/tallio-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Invoicing
- Greece
- France
- tax authority
- Software Integration
- Sandbox
---

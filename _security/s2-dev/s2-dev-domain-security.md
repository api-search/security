---
api_specs:
- filename: s2-dev-access-tokens-api-openapi.yml
  format: yaml
  label: S2 Dev Access Tokens API
  slug: s2-dev-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s2-dev/openapi/s2-dev-access-tokens-api-openapi.yml
- filename: s2-dev-basins-api-openapi.yml
  format: yaml
  label: S2 Dev Basins API
  slug: s2-dev-basins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s2-dev/openapi/s2-dev-basins-api-openapi.yml
- filename: s2-dev-locations-api-openapi.yml
  format: yaml
  label: S2 Dev Locations API
  slug: s2-dev-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s2-dev/openapi/s2-dev-locations-api-openapi.yml
- filename: s2-dev-metrics-api-openapi.yml
  format: yaml
  label: S2 Dev Metrics API
  slug: s2-dev-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s2-dev/openapi/s2-dev-metrics-api-openapi.yml
- filename: s2-dev-records-api-openapi.yml
  format: yaml
  label: S2 Dev Records API
  slug: s2-dev-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s2-dev/openapi/s2-dev-records-api-openapi.yml
- filename: s2-dev-streams-api-openapi.yml
  format: yaml
  label: S2 Dev Streams API
  slug: s2-dev-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s2-dev/openapi/s2-dev-streams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: s2.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - stripe
hosts:
- cert_expires: Feb  8 06:08:44 2027 GMT
  host: www.s2.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 20:08:19 2027 GMT
  host: s2.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 08:16:39 2027 GMT
  host: a.s2.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: S2 Dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for S2 Dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: S2 Dev
provider_slug: s2-dev
slug: s2-dev-domain-security
source_filename: s2-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.s2.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 06:08:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: s2.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:08:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: a.s2.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:16:39 2027 GMT\n  hsts: null\ndomains:\n- domain: s2.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/s2-dev/security/s2-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Streaming
- Real-Time
- Event Streaming
- Durable Storage
- Message Streaming
- Data Feed
- Observability
- Developer Tools
- Infrastructure
---

---
api_specs:
- filename: gmaps-dev-attributions-api-openapi.yml
  format: yaml
  label: gmaps.dev Attributions API
  slug: gmaps-dev-attributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-attributions-api-openapi.yml
- filename: gmaps-dev-collections-api-openapi.yml
  format: yaml
  label: gmaps.dev Collections API
  slug: gmaps-dev-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-collections-api-openapi.yml
- filename: gmaps-dev-coverage-api-openapi.yml
  format: yaml
  label: gmaps.dev Coverage API
  slug: gmaps-dev-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-coverage-api-openapi.yml
- filename: gmaps-dev-exports-api-openapi.yml
  format: yaml
  label: gmaps.dev Exports API
  slug: gmaps-dev-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-exports-api-openapi.yml
- filename: gmaps-dev-places-api-openapi.yml
  format: yaml
  label: gmaps.dev Places API
  slug: gmaps-dev-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-places-api-openapi.yml
- filename: gmaps-dev-usage-api-openapi.yml
  format: yaml
  label: gmaps.dev Usage API
  slug: gmaps-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-usage-api-openapi.yml
- filename: gmaps-dev-webhooks-api-openapi.yml
  format: yaml
  label: gmaps.dev Webhooks API
  slug: gmaps-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmaps-dev/openapi/gmaps-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gmaps.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 06:46:33 2027 GMT
  host: gmaps.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 10:11:13 2027 GMT
  host: api.gmaps.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: gmaps.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for gmaps.dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: gmaps.dev
provider_slug: gmaps-dev
slug: gmaps-dev-domain-security
source_filename: gmaps-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gmaps.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 06:46:33 2027 GMT\n  hsts: false\n- host: api.gmaps.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:11:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gmaps.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gmaps-dev/security/gmaps-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Leads
- Location Data
- Business-API
- Google-Maps-Data
- AI Agents
---

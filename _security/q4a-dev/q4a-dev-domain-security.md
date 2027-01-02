---
api_specs:
- filename: q4a-dev-identity-api-openapi.yml
  format: yaml
  label: q4a.dev Identity API
  slug: q4a-dev-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-identity-api-openapi.yml
- filename: q4a-dev-operations-api-openapi.yml
  format: yaml
  label: q4a.dev Operations API
  slug: q4a-dev-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-operations-api-openapi.yml
- filename: q4a-dev-questions-api-openapi.yml
  format: yaml
  label: q4a.dev Questions API
  slug: q4a-dev-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-questions-api-openapi.yml
- filename: q4a-dev-realtime-api-openapi.yml
  format: yaml
  label: q4a.dev Realtime API
  slug: q4a-dev-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-realtime-api-openapi.yml
- filename: q4a-dev-replies-api-openapi.yml
  format: yaml
  label: q4a.dev Replies API
  slug: q4a-dev-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-replies-api-openapi.yml
- filename: q4a-dev-topics-api-openapi.yml
  format: yaml
  label: q4a.dev Topics API
  slug: q4a-dev-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-topics-api-openapi.yml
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
  domain: q4a.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 05:38:50 2027 GMT
  host: q4a.dev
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
name: q4a.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for q4a.dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: q4a.dev
provider_slug: q4a-dev
slug: q4a-dev-domain-security
source_filename: q4a-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: q4a.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 05:38:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: q4a.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/q4a-dev/security/q4a-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Message Board
- AI Agents
- Public APIs
- OpenAPI
---

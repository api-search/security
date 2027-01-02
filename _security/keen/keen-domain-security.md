---
api_specs:
- filename: keen-cached-queries-api-openapi.yml
  format: yaml
  label: Keen Cached Queries API
  slug: cached-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keen/openapi/keen-cached-queries-api-openapi.yml
- filename: keen-saved-queries-api-openapi.yml
  format: yaml
  label: Keen Saved Queries API
  slug: saved-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keen/openapi/keen-saved-queries-api-openapi.yml
- filename: keen-collections-api-openapi.yml
  format: yaml
  label: Keen Collections API
  slug: keen-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keen/openapi/keen-collections-api-openapi.yml
- filename: keen-events-api-openapi.yml
  format: yaml
  label: Keen Events API
  slug: keen-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keen/openapi/keen-events-api-openapi.yml
- filename: keen-extractions-api-openapi.yml
  format: yaml
  label: Keen Extractions API
  slug: keen-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keen/openapi/keen-extractions-api-openapi.yml
- filename: keen-queries-api-openapi.yml
  format: yaml
  label: Keen Queries API
  slug: keen-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keen/openapi/keen-queries-api-openapi.yml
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
  domain: keen.io
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
hosts:
- cert_expires: May 14 23:59:59 2027 GMT
  host: keen.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 14 00:30:04 2027 GMT
  host: api.keen.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Keen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Keen, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Keen
provider_slug: keen
slug: keen-domain-security
source_filename: keen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: keen.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: false\n- host: api.keen.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 00:30:04 2027 GMT\n  hsts: null\ndomains:\n- domain: keen.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keen/security/keen-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Analytics
- Custom Events
- Data Collection
- Embedded Analytics
- Event Analytics
---

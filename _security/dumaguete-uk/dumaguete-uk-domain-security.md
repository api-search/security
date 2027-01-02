---
api_specs:
- filename: dumaguete-uk-categories-api-openapi.yml
  format: yaml
  label: Dumaguete.uk Categories API
  slug: dumaguete-uk-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumaguete-uk/openapi/dumaguete-uk-categories-api-openapi.yml
- filename: dumaguete-uk-cities-api-openapi.yml
  format: yaml
  label: Dumaguete.uk Cities API
  slug: dumaguete-uk-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumaguete-uk/openapi/dumaguete-uk-cities-api-openapi.yml
- filename: dumaguete-uk-oembed-api-openapi.yml
  format: yaml
  label: Dumaguete.uk Oembed API
  slug: dumaguete-uk-oembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumaguete-uk/openapi/dumaguete-uk-oembed-api-openapi.yml
- filename: dumaguete-uk-place-api-openapi.yml
  format: yaml
  label: Dumaguete.uk Place API
  slug: dumaguete-uk-place-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumaguete-uk/openapi/dumaguete-uk-place-api-openapi.yml
- filename: dumaguete-uk-places-api-openapi.yml
  format: yaml
  label: Dumaguete.uk Places API
  slug: dumaguete-uk-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumaguete-uk/openapi/dumaguete-uk-places-api-openapi.yml
- filename: dumaguete-uk-search-api-openapi.yml
  format: yaml
  label: Dumaguete.uk Search API
  slug: dumaguete-uk-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumaguete-uk/openapi/dumaguete-uk-search-api-openapi.yml
- filename: dumaguete-uk-stats-api-openapi.yml
  format: yaml
  label: Dumaguete.uk Stats API
  slug: dumaguete-uk-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumaguete-uk/openapi/dumaguete-uk-stats-api-openapi.yml
- filename: dumaguete-uk-status-json-api-openapi.yml
  format: yaml
  label: Dumaguete.uk Status.json API
  slug: dumaguete-uk-status-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumaguete-uk/openapi/dumaguete-uk-status-json-api-openapi.yml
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
  domain: dumaguete.uk
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 22:20:20 2027 GMT
  host: dumaguete.uk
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dumaguete.uk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dumaguete.uk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dumaguete.uk
provider_slug: dumaguete-uk
slug: dumaguete-uk-domain-security
source_filename: dumaguete-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dumaguete.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 22:20:20 2027 GMT\n  hsts: false\ndomains:\n- domain: dumaguete.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dumaguete-uk/security/dumaguete-uk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- City Guide
- Philippines
- Relocation
- Cost of Living
- Healthcare
---

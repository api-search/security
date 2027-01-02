---
api_specs:
- filename: lenseo-io-account-api-openapi.yml
  format: yaml
  label: LenSEO Account API
  slug: lenseo-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-account-api-openapi.yml
- filename: lenseo-io-locations-api-openapi.yml
  format: yaml
  label: LenSEO Locations API
  slug: lenseo-io-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-locations-api-openapi.yml
- filename: lenseo-io-plan-api-openapi.yml
  format: yaml
  label: LenSEO Plan API
  slug: lenseo-io-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-plan-api-openapi.yml
- filename: lenseo-io-reports-api-openapi.yml
  format: yaml
  label: LenSEO Reports API
  slug: lenseo-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-reports-api-openapi.yml
- filename: lenseo-io-scans-api-openapi.yml
  format: yaml
  label: LenSEO Scans API
  slug: lenseo-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-scans-api-openapi.yml
- filename: lenseo-io-webhooks-api-openapi.yml
  format: yaml
  label: LenSEO Webhooks API
  slug: lenseo-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lenseo.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 26 09:54:37 2027 GMT
  host: lenseo.io
  hsts: true
  hsts_max_age: 63072000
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
name: LenSEO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LenSEO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LenSEO
provider_slug: lenseo-io
slug: lenseo-io-domain-security
source_filename: lenseo-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lenseo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:54:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lenseo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lenseo-io/security/lenseo-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Local SEO
- Google Maps
- Rank Tracking
- SEO
- AI Visibility
- Marketing
- MCP
---

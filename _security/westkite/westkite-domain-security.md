---
api_specs:
- filename: westkite-account-api-openapi.yml
  format: yaml
  label: West Kite Account API
  slug: westkite-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-account-api-openapi.yml
- filename: westkite-agent-api-openapi.yml
  format: yaml
  label: West Kite Agent API
  slug: westkite-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-agent-api-openapi.yml
- filename: westkite-find-api-openapi.yml
  format: yaml
  label: West Kite Find API
  slug: westkite-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-find-api-openapi.yml
- filename: westkite-meta-api-openapi.yml
  format: yaml
  label: West Kite Meta API
  slug: westkite-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-meta-api-openapi.yml
- filename: westkite-oauth-api-openapi.yml
  format: yaml
  label: West Kite OAuth API
  slug: westkite-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-oauth-api-openapi.yml
- filename: westkite-places-api-openapi.yml
  format: yaml
  label: West Kite Places API
  slug: westkite-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-places-api-openapi.yml
- filename: westkite-properties-api-openapi.yml
  format: yaml
  label: West Kite Properties API
  slug: westkite-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-properties-api-openapi.yml
- filename: westkite-public-api-openapi.yml
  format: yaml
  label: West Kite Public API
  slug: westkite-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-public-api-openapi.yml
- filename: westkite-research-api-openapi.yml
  format: yaml
  label: West Kite Research API
  slug: westkite-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westkite/openapi/westkite-research-api-openapi.yml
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
  domain: westkite.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 15:19:27 2027 GMT
  host: westkite.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 07:20:50 2027 GMT
  host: api.westkite.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 01:04:35 2027 GMT
  host: app.westkite.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: West Kite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for West Kite, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: West Kite
provider_slug: westkite
slug: westkite-domain-security
source_filename: westkite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: westkite.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 15:19:27 2027 GMT\n  hsts: false\n- host: api.westkite.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:20:50 2027 GMT\n  hsts: null\n- host: app.westkite.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 01:04:35 2027 GMT\n  hsts: false\ndomains:\n- domain: westkite.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/westkite/security/westkite-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Real Estate
- Geospatial
- Data API
- Property
- Analytics
---

---
api_specs:
- filename: asce-amplify-flood-api-openapi.yml
  format: yaml
  label: ASCE Amplify Flood API
  slug: asce-amplify-flood-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asce-amplify/openapi/asce-amplify-flood-api-openapi.yml
- filename: asce-amplify-ice-api-openapi.yml
  format: yaml
  label: ASCE Amplify Ice API
  slug: asce-amplify-ice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asce-amplify/openapi/asce-amplify-ice-api-openapi.yml
- filename: asce-amplify-rain-api-openapi.yml
  format: yaml
  label: ASCE Amplify Rain API
  slug: asce-amplify-rain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asce-amplify/openapi/asce-amplify-rain-api-openapi.yml
- filename: asce-amplify-seismic-api-openapi.yml
  format: yaml
  label: ASCE Amplify Seismic API
  slug: asce-amplify-seismic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asce-amplify/openapi/asce-amplify-seismic-api-openapi.yml
- filename: asce-amplify-snow-api-openapi.yml
  format: yaml
  label: ASCE Amplify Snow API
  slug: asce-amplify-snow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asce-amplify/openapi/asce-amplify-snow-api-openapi.yml
- filename: asce-amplify-tornado-api-openapi.yml
  format: yaml
  label: ASCE Amplify Tornado API
  slug: asce-amplify-tornado-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asce-amplify/openapi/asce-amplify-tornado-api-openapi.yml
- filename: asce-amplify-tsunami-api-openapi.yml
  format: yaml
  label: ASCE Amplify Tsunami API
  slug: asce-amplify-tsunami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asce-amplify/openapi/asce-amplify-tsunami-api-openapi.yml
- filename: asce-amplify-wind-api-openapi.yml
  format: yaml
  label: ASCE Amplify Wind API
  slug: asce-amplify-wind-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asce-amplify/openapi/asce-amplify-wind-api-openapi.yml
- filename: asce-amplify-health-check-api-openapi.yml
  format: yaml
  label: ASCE Amplify Health Check API
  slug: asce-amplify-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asce-amplify/openapi/asce-amplify-health-check-api-openapi.yml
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
  domain: asce.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 22 04:35:27 2027 GMT
  host: www.asce.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 19:17:05 2027 GMT
  host: amplify.asce.org
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 22 04:35:27 2027 GMT
  host: gis.asce.org
  hsts: false
  https: true
  https_record:
    alpn:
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
name: ASCE Amplify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ASCE Amplify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ASCE Amplify
provider_slug: asce-amplify
slug: asce-amplify-domain-security
source_filename: asce-amplify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.asce.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 04:35:27 2027 GMT\n  hsts: false\n- host: amplify.asce.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:17:05 2027 GMT\n  hsts: null\n- host: gis.asce.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 04:35:27 2027 GMT\n  hsts: false\ndomains:\n- domain: asce.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n\
  \  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/asce-amplify/security/asce-amplify-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Civil Engineering
- Hazard Data
- Engineering Standards
- Infrastructure
- Structural Engineering
- Geospatial
- Seismic
- Building Codes
- Standards Body
---

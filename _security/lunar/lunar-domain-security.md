---
api_specs:
- filename: lunar-configuration-api-openapi.yml
  format: yaml
  label: Lunar Configuration API
  slug: lunar-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-configuration-api-openapi.yml
- filename: lunar-discovery-api-openapi.yml
  format: yaml
  label: Lunar Discovery API
  slug: lunar-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-discovery-api-openapi.yml
- filename: lunar-doctor-api-openapi.yml
  format: yaml
  label: Lunar Doctor API
  slug: lunar-doctor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-doctor-api-openapi.yml
- filename: lunar-flows-api-openapi.yml
  format: yaml
  label: Lunar Flows API
  slug: lunar-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-flows-api-openapi.yml
- filename: lunar-handshake-api-openapi.yml
  format: yaml
  label: Lunar Handshake API
  slug: lunar-handshake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-handshake-api-openapi.yml
- filename: lunar-policies-api-openapi.yml
  format: yaml
  label: Lunar Policies API
  slug: lunar-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-policies-api-openapi.yml
- filename: lunar-health-api-openapi.yml
  format: yaml
  label: Lunar Health API
  slug: lunar-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-health-api-openapi.yml
- filename: lunar-proxy-api-openapi.yml
  format: yaml
  label: Lunar Proxy API
  slug: lunar-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-proxy-api-openapi.yml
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
  domain: lunar.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 28 08:09:26 2027 GMT
  host: www.lunar.dev
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar 15 20:18:45 2027 GMT
  host: docs.lunar.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: app.lunar.dev
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lunar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lunar, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lunar
provider_slug: lunar
slug: lunar-domain-security
source_filename: lunar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lunar.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 08:09:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.lunar.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 20:18:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.lunar.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: lunar.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lunar/security/lunar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Management
- API Gateway
- AI Gateway
- MCP Gateway
- Rate Limiting
- Quota Enforcement
- API Monetization
- Traffic Management
- API Governance
- Cost Controls
- Observability
---

---
api_specs:
- filename: pindataapi-com-airbnb-boutique-stays-markets-api-openapi.yml
  format: yaml
  label: PinData API Airbnb Boutique Stays & Markets API
  slug: pindataapi-com-airbnb-boutique-stays-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-airbnb-boutique-stays-markets-api-openapi.yml
- filename: pindataapi-com-creator-boards-profiles-api-openapi.yml
  format: yaml
  label: PinData API Creator Boards & Profiles API
  slug: pindataapi-com-creator-boards-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-creator-boards-profiles-api-openapi.yml
- filename: pindataapi-com-pinterest-visual-pins-palette-api-openapi.yml
  format: yaml
  label: PinData API Pinterest Visual Pins & Palette API
  slug: pindataapi-com-pinterest-visual-pins-palette-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-pinterest-visual-pins-palette-api-openapi.yml
- filename: pindataapi-com-system-telemetry-api-openapi.yml
  format: yaml
  label: PinData API System & Telemetry API
  slug: pindataapi-com-system-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-system-telemetry-api-openapi.yml
- filename: pindataapi-com-visual-discovery-api-openapi.yml
  format: yaml
  label: PinData API Visual Discovery API
  slug: pindataapi-com-visual-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-visual-discovery-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pindataapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 05:23:32 2027 GMT
  host: pindataapi.com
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
name: PinData API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PinData API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PinData API
provider_slug: pindataapi-com
slug: pindataapi-com-domain-security
source_filename: pindataapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pindataapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:23:32 2027 GMT\n  hsts: false\ndomains:\n- domain: pindataapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pindataapi-com/security/pindataapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Pinterest
- Visual Search
- Color Palettes
- Short-Term Rental
- Travel Data
- MCP
- x402
- Web Data
---

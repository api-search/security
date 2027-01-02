---
api_specs:
- filename: aviationhs-org-aircraft-api-openapi.yml
  format: yaml
  label: AviationHS Aircraft API
  slug: aviationhs-org-aircraft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationhs-org/openapi/aviationhs-org-aircraft-api-openapi.yml
- filename: aviationhs-org-airports-api-openapi.yml
  format: yaml
  label: AviationHS Airports API
  slug: aviationhs-org-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationhs-org/openapi/aviationhs-org-airports-api-openapi.yml
- filename: aviationhs-org-runway-api-openapi.yml
  format: yaml
  label: AviationHS Runway API
  slug: aviationhs-org-runway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationhs-org/openapi/aviationhs-org-runway-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: mcp.aviationhs.org
    published: true
  dnssec: true
  dnssec_validated: false
  domain: aviationhs.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 13:12:57 2027 GMT
  host: aviationhs.org
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 22 12:59:28 2027 GMT
  host: api.aviationhs.org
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AviationHS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AviationHS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: AviationHS
provider_slug: aviationhs-org
slug: aviationhs-org-domain-security
source_filename: aviationhs-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aviationhs.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 13:12:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.aviationhs.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 12:59:28 2027 GMT\n  hsts: false\ndomains:\n- domain: aviationhs.org\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.aviationhs.org\n      alpn:\n      - mcp\n\
  \    agents: []\n"
source_yaml_url: https://artifacts.apis.io/aviationhs-org/security/aviationhs-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Private-Jet
- Charter
- Aviation
- Quote Engine
- MCP
---

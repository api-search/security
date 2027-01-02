---
api_specs:
- filename: tabfleet-com-health-api-openapi.yml
  format: yaml
  label: Tabfleet Health API
  slug: tabfleet-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabfleet-com/openapi/tabfleet-com-health-api-openapi.yml
- filename: tabfleet-com-sessions-api-openapi.yml
  format: yaml
  label: Tabfleet Sessions API
  slug: tabfleet-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabfleet-com/openapi/tabfleet-com-sessions-api-openapi.yml
- filename: tabfleet-com-usage-api-openapi.yml
  format: yaml
  label: Tabfleet Usage API
  slug: tabfleet-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabfleet-com/openapi/tabfleet-com-usage-api-openapi.yml
- filename: tabfleet-com-viewer-settings-api-openapi.yml
  format: yaml
  label: Tabfleet Viewer Settings API
  slug: tabfleet-com-viewer-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabfleet-com/openapi/tabfleet-com-viewer-settings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: tabfleet.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: tabfleet.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 18:37:56 2027 GMT
  host: tabfleet.com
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
- cert_expires: Feb  8 01:58:37 2027 GMT
  host: api.tabfleet.com
  hsts: null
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
name: Tabfleet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tabfleet, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Tabfleet
provider_slug: tabfleet-com
slug: tabfleet-com-domain-security
source_filename: tabfleet-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tabfleet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:37:56 2027 GMT\n  hsts: false\n- host: api.tabfleet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 01:58:37 2027 GMT\n  hsts: null\ndomains:\n- domain: tabfleet.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: tabfleet.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/tabfleet-com/security/tabfleet-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Cloud
- Browser
- Artificial Intelligence
- Automation
- MCP
---

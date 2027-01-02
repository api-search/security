---
api_specs:
- filename: cdldotguide-com-index-json-api-openapi.yml
  format: yaml
  label: CDL Waypoint Index.json API
  slug: cdldotguide-com-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdldotguide-com/openapi/cdldotguide-com-index-json-api-openapi.yml
- filename: cdldotguide-com-states-api-openapi.yml
  format: yaml
  label: CDL Waypoint States API
  slug: cdldotguide-com-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdldotguide-com/openapi/cdldotguide-com-states-api-openapi.yml
- filename: cdldotguide-com-states-json-api-openapi.yml
  format: yaml
  label: CDL Waypoint States.json API
  slug: cdldotguide-com-states-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdldotguide-com/openapi/cdldotguide-com-states-json-api-openapi.yml
- filename: cdldotguide-com-tools-json-api-openapi.yml
  format: yaml
  label: CDL Waypoint Tools.json API
  slug: cdldotguide-com-tools-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdldotguide-com/openapi/cdldotguide-com-tools-json-api-openapi.yml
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
  domain: cdldotguide.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 15:27:57 2027 GMT
  host: cdldotguide.com
  hsts: true
  hsts_max_age: 15552000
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
name: CDL Waypoint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CDL Waypoint, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CDL Waypoint
provider_slug: cdldotguide-com
slug: cdldotguide-com-domain-security
source_filename: cdldotguide-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cdldotguide.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 15:27:57 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: cdldotguide.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cdldotguide-com/security/cdldotguide-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Transportation
- Licensing
- Education
- Data API
- United States
---

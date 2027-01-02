---
api_specs:
- filename: pinnodds-com-drops-api-openapi.yml
  format: yaml
  label: pinnodds-com Drops API
  slug: pinnodds-com-drops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnodds-com/openapi/pinnodds-com-drops-api-openapi.yml
- filename: pinnodds-com-health-api-openapi.yml
  format: yaml
  label: pinnodds-com Health API
  slug: pinnodds-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnodds-com/openapi/pinnodds-com-health-api-openapi.yml
- filename: pinnodds-com-kit-api-openapi.yml
  format: yaml
  label: pinnodds-com Kit API
  slug: pinnodds-com-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnodds-com/openapi/pinnodds-com-kit-api-openapi.yml
- filename: pinnodds-com-ping-api-openapi.yml
  format: yaml
  label: pinnodds-com Ping API
  slug: pinnodds-com-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnodds-com/openapi/pinnodds-com-ping-api-openapi.yml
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
  domain: pinnodds.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 00:22:31 2027 GMT
  host: pinnodds.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pinnodds-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pinnodds-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: pinnodds-com
provider_slug: pinnodds-com
slug: pinnodds-com-domain-security
source_filename: pinnodds-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinnodds.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 00:22:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: pinnodds.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinnodds-com/security/pinnodds-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports
- Odds
- Real-Time
- Pinnacle
---

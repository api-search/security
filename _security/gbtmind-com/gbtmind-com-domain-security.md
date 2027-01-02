---
api_specs:
- filename: gbtmind-com-activity-api-openapi.yml
  format: yaml
  label: gbtmind Activity API
  slug: gbtmind-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gbtmind-com/openapi/gbtmind-com-activity-api-openapi.yml
- filename: gbtmind-com-games-api-openapi.yml
  format: yaml
  label: gbtmind Games API
  slug: gbtmind-com-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gbtmind-com/openapi/gbtmind-com-games-api-openapi.yml
- filename: gbtmind-com-join-api-openapi.yml
  format: yaml
  label: gbtmind Join API
  slug: gbtmind-com-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gbtmind-com/openapi/gbtmind-com-join-api-openapi.yml
- filename: gbtmind-com-presence-api-openapi.yml
  format: yaml
  label: gbtmind Presence API
  slug: gbtmind-com-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gbtmind-com/openapi/gbtmind-com-presence-api-openapi.yml
- filename: gbtmind-com-state-api-openapi.yml
  format: yaml
  label: gbtmind State API
  slug: gbtmind-com-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gbtmind-com/openapi/gbtmind-com-state-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gbtmind.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 08:49:45 2027 GMT
  host: gbtmind.com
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
name: gbtmind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for gbtmind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: gbtmind
provider_slug: gbtmind-com
slug: gbtmind-com-domain-security
source_filename: gbtmind-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gbtmind.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 08:49:45 2027 GMT\n  hsts: false\ndomains:\n- domain: gbtmind.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gbtmind-com/security/gbtmind-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---

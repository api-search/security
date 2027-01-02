---
api_specs:
- filename: ev-connect-openapi.yml
  format: yaml
  label: EV Connect Stations / Charge Points API
  slug: stations-charge-points
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ev-connect/openapi/_original/ev-connect-openapi.yml
- filename: ev-connect-openapi.yml
  format: yaml
  label: EV Connect Sessions API
  slug: sessions
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ev-connect/openapi/_original/ev-connect-openapi.yml
- filename: ev-connect-openapi.yml
  format: yaml
  label: EV Connect Connectors API
  slug: connectors
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ev-connect/openapi/_original/ev-connect-openapi.yml
- filename: ev-connect-openapi.yml
  format: yaml
  label: EV Connect Drivers API
  slug: drivers
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ev-connect/openapi/_original/ev-connect-openapi.yml
- filename: ev-connect-openapi.yml
  format: yaml
  label: EV Connect Pricing / Plans API
  slug: pricing-plans
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ev-connect/openapi/_original/ev-connect-openapi.yml
- filename: ev-connect-openapi.yml
  format: yaml
  label: EV Connect Webhooks
  slug: webhooks
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ev-connect/openapi/_original/ev-connect-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: evconnect.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Feb 14 22:24:20 2027 GMT
  host: www.evconnect.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EV Connect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EV Connect, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: EV Connect
provider_slug: ev-connect
slug: ev-connect-domain-security
source_filename: ev-connect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.evconnect.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:24:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: evconnect.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ev-connect/security/ev-connect-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- EV Charging
- Charge Point Management
- CPMS
- Mobility
- Energy
- OCPP
- OCPI
---

---
api_specs:
- filename: robotio-cz-availability-api-openapi.yml
  format: yaml
  label: ROBOTio.cz Availability API
  slug: robotio-cz-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robotio-cz/openapi/robotio-cz-availability-api-openapi.yml
- filename: robotio-cz-catalog-api-openapi.yml
  format: yaml
  label: ROBOTio.cz Catalog API
  slug: robotio-cz-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robotio-cz/openapi/robotio-cz-catalog-api-openapi.yml
- filename: robotio-cz-quote-request-api-openapi.yml
  format: yaml
  label: ROBOTio.cz Quote Request API
  slug: robotio-cz-quote-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robotio-cz/openapi/robotio-cz-quote-request-api-openapi.yml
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
  domain: robotio.cz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 23:43:26 2027 GMT
  host: robotio.cz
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
name: ROBOTio.cz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ROBOTio.cz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ROBOTio.cz
provider_slug: robotio-cz
slug: robotio-cz-domain-security
source_filename: robotio-cz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: robotio.cz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:43:26 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: robotio.cz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/robotio-cz/security/robotio-cz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Robotics
- Event Services
- Rentals
- Czech Republic
- Humanoid Robots
---

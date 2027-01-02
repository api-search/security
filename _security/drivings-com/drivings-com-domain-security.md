---
api_specs:
- filename: drivings-com-discovery-api-openapi.yml
  format: yaml
  label: Drivings Discovery API
  slug: drivings-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivings-com/openapi/drivings-com-discovery-api-openapi.yml
- filename: drivings-com-planning-api-openapi.yml
  format: yaml
  label: Drivings Planning API
  slug: drivings-com-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drivings-com/openapi/drivings-com-planning-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: drivings.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 12:00:23 2027 GMT
  host: drivings.com
  hsts: true
  hsts_max_age: 63072000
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
name: Drivings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Drivings, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Drivings
provider_slug: drivings-com
slug: drivings-com-domain-security
source_filename: drivings-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: drivings.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:00:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: drivings.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/drivings-com/security/drivings-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Driving
- Education
- United Kingdom
- US
---

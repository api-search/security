---
api_specs:
- filename: factory-i-o-tag-values-api-openapi.yml
  format: yaml
  label: FACTORY I/O Tag Values API
  slug: factory-i-o-tag-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-i-o/openapi/factory-i-o-tag-values-api-openapi.yml
- filename: factory-i-o-tag-values-by-name-api-openapi.yml
  format: yaml
  label: FACTORY I/O Tag Values by Name API
  slug: factory-i-o-tag-values-by-name-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-i-o/openapi/factory-i-o-tag-values-by-name-api-openapi.yml
- filename: factory-i-o-tags-api-openapi.yml
  format: yaml
  label: FACTORY I/O Tags API
  slug: factory-i-o-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-i-o/openapi/factory-i-o-tags-api-openapi.yml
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
  domain: factoryio.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 23:31:26 2027 GMT
  host: factoryio.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:31:26 2027 GMT
  host: docs.factoryio.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FACTORY I/O Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FACTORY I/O, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FACTORY I/O
provider_slug: factory-i-o
slug: factory-i-o-domain-security
source_filename: factory-i-o-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: factoryio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:31:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: docs.factoryio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:31:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: factoryio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/factory-i-o/security/factory-i-o-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Industrial Automation
- Simulation
- Software Simulation
---

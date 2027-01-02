---
api_specs:
- filename: actionbuilder-org-openapi-generated.yml
  format: yaml
  label: Action Builder API
  slug: actionbuilder-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbuilder-org/openapi/_ae-authored/actionbuilder-org-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: actionbuilder.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 15:36:46 2027 GMT
  host: actionbuilder.org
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
name: Action Builder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Action Builder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Action Builder
provider_slug: actionbuilder-org
slug: actionbuilder-org-domain-security
source_filename: actionbuilder-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: actionbuilder.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:36:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: actionbuilder.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/actionbuilder-org/security/actionbuilder-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Organizing
- Labor Unions
- Advocacy
- CRM
- OSDI
- HAL
- Nonprofit
---

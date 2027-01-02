---
api_specs:
- filename: eldercareresourceplanning-org-openapi-generated.yml
  format: yaml
  label: Eldercare Resource Planning API
  slug: eldercareresourceplanning-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eldercareresourceplanning-org/openapi/_ae-authored/eldercareresourceplanning-org-openapi-generated.yml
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
  domain: eldercareresourceplanning.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 19:09:54 2027 GMT
  host: eldercareresourceplanning.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 10 14:46:13 2027 GMT
  host: api.eldercareresourceplanning.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Eldercare Resource Planning Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eldercare Resource Planning, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Eldercare Resource Planning
provider_slug: eldercareresourceplanning-org
slug: eldercareresourceplanning-org-domain-security
source_filename: eldercareresourceplanning-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eldercareresourceplanning.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:09:54 2027 GMT\n  hsts: false\n- host: api.eldercareresourceplanning.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 14:46:13 2027 GMT\n  hsts: false\ndomains:\n- domain: eldercareresourceplanning.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eldercareresourceplanning-org/security/eldercareresourceplanning-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Healthcare
- Medicaid
- Senior Care
- Planning
- Family Support
---

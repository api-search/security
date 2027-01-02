---
api_specs:
- filename: gnu-taler-openapi-generated.yml
  format: yaml
  label: GNU Taler API
  slug: gnu-taler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnu-taler/openapi/_ae-authored/gnu-taler-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: taler.net
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 01:51:22 2027 GMT
  host: www.taler.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 50
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 12 01:51:22 2027 GMT
  host: docs.taler.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 50
    target: .
  tls_version: TLSv1.3
- host: merchant-backend.demo.taler.net
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GNU Taler Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GNU Taler, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: GNU Taler
provider_slug: gnu-taler
slug: gnu-taler-domain-security
source_filename: gnu-taler-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.taler.net\n  https_record:\n    present: true\n    priority: 50\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 01:51:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.taler.net\n  https_record:\n    present: true\n    priority: 50\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 01:51:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: merchant-backend.demo.taler.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: taler.net\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 128 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gnu-taler/security/gnu-taler-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Ecash
- Open Source
- Finance
- Privacy
---

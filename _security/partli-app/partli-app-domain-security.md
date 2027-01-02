---
api_specs:
- filename: partli-app-guides-openapi-generated.yml
  format: yaml
  label: Partli guides API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partli-app/openapi/_ae-authored/partli-app-guides-openapi-generated.yml
- filename: partli-app-install-openapi-generated.yml
  format: yaml
  label: Partli install API
  slug: install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partli-app/openapi/_ae-authored/partli-app-install-openapi-generated.yml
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
  domain: partli.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 07:38:17 2027 GMT
  host: partli.app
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
name: Partli Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Partli, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Partli
provider_slug: partli-app
slug: partli-app-domain-security
source_filename: partli-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: partli.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:38:17 2027 GMT\n  hsts: false\ndomains:\n- domain: partli.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/partli-app/security/partli-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Affiliates
- Software-as-a-Service
- Artificial Intelligence
- Payments
- Partner Programs
---

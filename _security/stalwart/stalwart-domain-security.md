---
api_specs:
- filename: stalwart-auth-openapi-generated.yml
  format: yaml
  label: Stalwart Auth overview API
  slug: auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalwart/openapi/_ae-authored/stalwart-auth-openapi-generated.yml
- filename: stalwart-core-openapi-generated.yml
  format: yaml
  label: Stalwart core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalwart/openapi/_ae-authored/stalwart-core-openapi-generated.yml
- filename: stalwart-http-openapi-generated.yml
  format: yaml
  label: Stalwart HTTP overview API
  slug: http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalwart/openapi/_ae-authored/stalwart-http-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: stalw.art
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Feb  8 20:57:12 2027 GMT
  host: stalw.art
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
- cert_expires: Jan 18 21:27:42 2027 GMT
  host: get.stalw.art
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Stalwart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stalwart, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Stalwart
provider_slug: stalwart
slug: stalwart-domain-security
source_filename: stalwart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stalw.art\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:57:12 2027 GMT\n  hsts: false\n- host: get.stalw.art\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:27:42 2027 GMT\n  hsts: false\ndomains:\n- domain: stalw.art\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stalwart/security/stalwart-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Email
- Open Source
- Rust
- Collaboration
- Servers
- Company
---

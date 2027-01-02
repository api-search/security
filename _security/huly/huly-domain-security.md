---
api_specs:
- filename: huly-openapi.yml
  format: yaml
  label: Huly Platform SDK
  slug: huly-platform-sdk
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huly/openapi/_original/huly-openapi.yml
- filename: huly-openapi.yml
  format: yaml
  label: Huly Cloud
  slug: huly-cloud
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huly/openapi/_original/huly-openapi.yml
- filename: huly-openapi.yml
  format: yaml
  label: Huly Tracker
  slug: huly-tracker
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huly/openapi/_original/huly-openapi.yml
- filename: huly-openapi.yml
  format: yaml
  label: Huly Documents
  slug: huly-documents
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huly/openapi/_original/huly-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: huly.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 15:03:42 2027 GMT
  host: huly.io
  hsts: false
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
name: Huly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Huly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Huly
provider_slug: huly
slug: huly-domain-security
source_filename: huly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: huly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:03:42 2027 GMT\n  hsts: false\ndomains:\n- domain: huly.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/huly/security/huly-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Project Management
- Collaboration
- Open Source
- Productivity
- SDK
---

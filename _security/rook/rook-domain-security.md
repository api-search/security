---
api_specs:
- filename: rook-buckets-api-openapi.yml
  format: yaml
  label: Rook Buckets API
  slug: rook-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rook/openapi/rook-buckets-api-openapi.yml
- filename: rook-multipart-uploads-api-openapi.yml
  format: yaml
  label: Rook Multipart Uploads API
  slug: rook-multipart-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rook/openapi/rook-multipart-uploads-api-openapi.yml
- filename: rook-objects-api-openapi.yml
  format: yaml
  label: Rook Objects API
  slug: rook-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rook/openapi/rook-objects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rook.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 30 03:56:32 2027 GMT
  host: rook.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Rook
provider_slug: rook
slug: rook-domain-security
source_filename: rook-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rook.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 03:56:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: rook.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rook/security/rook-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Block Storage
- CNCF
- Ceph
- Cloud-Native
- File Storage
- Graduated
- Kubernetes
- Object Storage
- Orchestration
- Storage
---

---
api_specs:
- filename: fabric-so-openapi-generated.yml
  format: yaml
  label: Fabric API
  slug: fabric-so-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-so/openapi/_ae-authored/fabric-so-openapi-generated.yml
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
  domain: fabric.so
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 12:37:52 2027 GMT
  host: fabric.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: developers.fabric.so
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 16 01:22:27 2027 GMT
  host: api.fabric.so
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fabric Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fabric, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fabric
provider_slug: fabric-so
slug: fabric-so-domain-security
source_filename: fabric-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fabric.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 12:37:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.fabric.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: false\n- host: api.fabric.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 16 01:22:27 2027 GMT\n  hsts: null\ndomains:\n- domain: fabric.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fabric-so/security/fabric-so-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Workspace
- File Storage
- Integration
---

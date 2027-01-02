---
api_specs:
- filename: patinadata-xyz-openapi-generated.yml
  format: yaml
  label: Patina API
  slug: patinadata-xyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patinadata-xyz/openapi/_ae-authored/patinadata-xyz-openapi-generated.yml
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
  domain: patinadata.xyz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 04:56:21 2027 GMT
  host: patinadata.xyz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Patina Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patina, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Patina
provider_slug: patinadata-xyz
slug: patinadata-xyz-domain-security
source_filename: patinadata-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: patinadata.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 04:56:21 2027 GMT\n  hsts: null\ndomains:\n- domain: patinadata.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/patinadata-xyz/security/patinadata-xyz-domain-security.yml
summary_line: TLSv1.3
tags:
- Identity
- Decentralized
- Human Verification
- Open Source
---

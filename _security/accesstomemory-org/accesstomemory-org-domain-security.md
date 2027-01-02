---
api_specs:
- filename: accesstomemory-org-openapi-generated.yml
  format: yaml
  label: AtoM REST API
  slug: atom-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accesstomemory-org/openapi/_ae-authored/accesstomemory-org-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: accesstomemory.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 01:30:44 2027 GMT
  host: accesstomemory.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AtoM (Access to Memory) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AtoM (Access to Memory), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: AtoM (Access to Memory)
provider_slug: accesstomemory-org
slug: accesstomemory-org-domain-security
source_filename: accesstomemory-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: accesstomemory.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:30:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: accesstomemory.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/accesstomemory-org/security/accesstomemory-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Archives
- Archival Description
- Cultural Heritage
- Open Source
- OAI-PMH
- Digital Preservation
- Metadata
- Self-Hosted
---

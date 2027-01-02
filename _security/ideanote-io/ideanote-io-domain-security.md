---
api_specs:
- filename: ideanote-io-openapi-generated.yml
  format: yaml
  label: Ideanote API
  slug: ideanote-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ideanote-io/openapi/_ae-authored/ideanote-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ideanote.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 19:19:32 2027 GMT
  host: ideanote.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:47:54 2027 GMT
  host: api.ideanote.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ideanote Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ideanote, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ideanote
provider_slug: ideanote-io
slug: ideanote-io-domain-security
source_filename: ideanote-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ideanote.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:19:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ideanote.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:47:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ideanote.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ideanote-io/security/ideanote-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Innovation
- Collaboration
- Idea Management
- Enterprise
---

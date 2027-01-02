---
api_specs:
- filename: foliowiki-online-openapi-generated.yml
  format: yaml
  label: Folio API
  slug: foliowiki-online-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foliowiki-online/openapi/_ae-authored/foliowiki-online-openapi-generated.yml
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
  domain: foliowiki.online
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 01:58:09 2027 GMT
  host: foliowiki.online
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 01:57:45 2027 GMT
  host: demo.foliowiki.online
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Folio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Folio, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Folio
provider_slug: foliowiki-online
slug: foliowiki-online-domain-security
source_filename: foliowiki-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foliowiki.online\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 01:58:09 2027 GMT\n  hsts: false\n- host: demo.foliowiki.online\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 01:57:45 2027 GMT\n  hsts: false\ndomains:\n- domain: foliowiki.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foliowiki-online/security/foliowiki-online-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Wiki
- Documentation
- Open Source
- Self-Hosted
- Git-based
- Collaboration
- AI Assistant
- Docs as Code
---

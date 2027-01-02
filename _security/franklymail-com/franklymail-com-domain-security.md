---
api_specs:
- filename: franklymail-com-openapi-generated.yml
  format: yaml
  label: FranklyMail API
  slug: franklymail-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklymail-com/openapi/_ae-authored/franklymail-com-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: franklymail.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 12:56:13 2027 GMT
  host: franklymail.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FranklyMail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FranklyMail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FranklyMail
provider_slug: franklymail-com
slug: franklymail-com-domain-security
source_filename: franklymail-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: franklymail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 12:56:13 2027 GMT\n  hsts: false\ndomains:\n- domain: franklymail.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/franklymail-com/security/franklymail-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email
- Collaboration
- Software-as-a-Service
- Small Business
- Privacy
---

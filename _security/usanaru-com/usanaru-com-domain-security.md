---
api_specs:
- filename: usanaru-com-openapi-generated.yml
  format: yaml
  label: USAnaru API
  slug: usanaru-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usanaru-com/openapi/_ae-authored/usanaru-com-openapi-generated.yml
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
  domain: usanaru.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: usanaru.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: USAnaru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for USAnaru, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: USAnaru
provider_slug: usanaru-com
slug: usanaru-com-domain-security
source_filename: usanaru-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usanaru.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: usanaru.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usanaru-com/security/usanaru-com-domain-security.yml
summary_line: DMARC
tags:
- Education
- International Students
- Boarding Schools
- Data Platform
---

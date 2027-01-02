---
api_specs:
- filename: webhook-toolkit-com-openapi-generated.yml
  format: yaml
  label: Webhook Toolkit API
  slug: webhook-toolkit-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhook-toolkit-com/openapi/_ae-authored/webhook-toolkit-com-openapi-generated.yml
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
  domain: webhook-toolkit.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 08:23:15 2027 GMT
  host: webhook-toolkit.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Webhook Toolkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Webhook Toolkit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Webhook Toolkit
provider_slug: webhook-toolkit-com
slug: webhook-toolkit-com-domain-security
source_filename: webhook-toolkit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webhook-toolkit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 08:23:15 2027 GMT\n  hsts: false\ndomains:\n- domain: webhook-toolkit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webhook-toolkit-com/security/webhook-toolkit-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Webhook
- Developer Tools
- API Testing
- CLI
---

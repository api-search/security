---
api_specs:
- filename: salvy-outgoing-webhooks-api-openapi.yml
  format: yaml
  label: Salvy Outgoing Webhooks API
  slug: salvy-outgoing-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salvy/openapi/salvy-outgoing-webhooks-api-openapi.yml
- filename: salvy-public-api-api-openapi.yml
  format: yaml
  label: Salvy Public API
  slug: salvy-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salvy/openapi/salvy-public-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: salvy.com.br
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar 15 17:54:42 2027 GMT
  host: www.salvy.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Salvy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Salvy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Salvy
provider_slug: salvy
slug: salvy-domain-security
source_filename: salvy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.salvy.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 17:54:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: salvy.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salvy/security/salvy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Telecommunications
- Mobile
- eSIM
- Virtual Numbers
- SMS
- Webhooks
- Brazil
---

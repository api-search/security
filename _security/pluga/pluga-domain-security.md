---
api_specs:
- filename: pluga-actions-api-openapi.yml
  format: yaml
  label: Pluga Actions API
  slug: pluga-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluga/openapi/pluga-actions-api-openapi.yml
- filename: pluga-basicinfo-api-openapi.yml
  format: yaml
  label: Pluga Basic Info API
  slug: pluga-basicinfo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluga/openapi/pluga-basicinfo-api-openapi.yml
- filename: pluga-helpers-api-openapi.yml
  format: yaml
  label: Pluga Helpers API
  slug: pluga-helpers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluga/openapi/pluga-helpers-api-openapi.yml
- filename: pluga-triggers-api-openapi.yml
  format: yaml
  label: Pluga Triggers API
  slug: pluga-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluga/openapi/pluga-triggers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: pluga.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb  4 19:15:13 2027 GMT
  host: pluga.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pluga Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pluga, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pluga
provider_slug: pluga
slug: pluga-domain-security
source_filename: pluga-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pluga.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 19:15:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pluga.co\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pluga/security/pluga-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Automation
- Integration
- No-Code
- Brazil
---

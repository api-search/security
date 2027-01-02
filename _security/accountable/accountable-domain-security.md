---
api_specs:
- filename: accountable-nav-api-openapi.yml
  format: yaml
  label: Accountable NAV API
  slug: accountable-nav-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountable/openapi/accountable-nav-api-openapi.yml
- filename: accountable-proof-of-reserves-api-openapi.yml
  format: yaml
  label: Accountable Proof of Reserves API
  slug: accountable-proof-of-reserves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountable/openapi/accountable-proof-of-reserves-api-openapi.yml
- filename: accountable-redemption-api-openapi.yml
  format: yaml
  label: Accountable Redemption API
  slug: accountable-redemption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountable/openapi/accountable-redemption-api-openapi.yml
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
  domain: accountable.capital
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 00:14:15 2027 GMT
  host: accountable.capital
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: Accountable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Accountable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Accountable
provider_slug: accountable
slug: accountable-domain-security
source_filename: accountable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: accountable.capital\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:14:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: accountable.capital\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/accountable/security/accountable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
---

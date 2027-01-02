---
api_specs:
- filename: found-business-openapi.yml
  format: yaml
  label: Found Banking
  slug: found-banking
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found-business/openapi/_original/found-business-openapi.yml
- filename: found-business-openapi.yml
  format: yaml
  label: Found Bookkeeping
  slug: found-bookkeeping
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found-business/openapi/_original/found-business-openapi.yml
- filename: found-business-openapi.yml
  format: yaml
  label: Found Taxes
  slug: found-taxes
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found-business/openapi/_original/found-business-openapi.yml
- filename: found-business-openapi.yml
  format: yaml
  label: Found Invoicing
  slug: found-invoicing
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found-business/openapi/_original/found-business-openapi.yml
- filename: found-business-openapi.yml
  format: yaml
  label: Found Contractor Management
  slug: found-contractors
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found-business/openapi/_original/found-business-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: found.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Mar 13 15:00:06 2027 GMT
  host: found.com
  hsts: true
  hsts_max_age: 63072000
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
name: Found Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Found, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Found
provider_slug: found-business
slug: found-business-domain-security
source_filename: found-business-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: found.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:00:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: found.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/found-business/security/found-business-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Business Banking
- Bookkeeping
- Tax
- Self-Employed
- Banking
- Payments
- Small Business
---

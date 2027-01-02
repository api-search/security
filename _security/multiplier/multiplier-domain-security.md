---
api_specs:
- filename: multiplier-openapi.yml
  format: yaml
  label: Multiplier Members API
  slug: members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multiplier/openapi/_original/multiplier-openapi.yml
- filename: multiplier-openapi.yml
  format: yaml
  label: Multiplier Contracts API
  slug: contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multiplier/openapi/_original/multiplier-openapi.yml
- filename: multiplier-openapi.yml
  format: yaml
  label: Multiplier Payroll API
  slug: payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multiplier/openapi/_original/multiplier-openapi.yml
- filename: multiplier-openapi.yml
  format: yaml
  label: Multiplier Payments API
  slug: payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multiplier/openapi/_original/multiplier-openapi.yml
- filename: multiplier-openapi.yml
  format: yaml
  label: Multiplier Time Off API
  slug: time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multiplier/openapi/_original/multiplier-openapi.yml
- filename: multiplier-openapi.yml
  format: yaml
  label: Multiplier Invoices API
  slug: invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multiplier/openapi/_original/multiplier-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usemultiplier.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 13 17:43:06 2027 GMT
  host: www.usemultiplier.com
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
- cert_expires: Feb  9 17:55:52 2027 GMT
  host: help.usemultiplier.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  9 11:03:18 2027 GMT
  host: api.usemultiplier.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Multiplier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Multiplier, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Multiplier
provider_slug: multiplier
slug: multiplier-domain-security
source_filename: multiplier-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usemultiplier.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:43:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.usemultiplier.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:55:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.usemultiplier.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:03:18 2027 GMT\n  hsts: null\ndomains:\n- domain: usemultiplier.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n\
  \  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/multiplier/security/multiplier-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Employer of Record
- Global Employment
- Payroll
- Human Resources
- Contractors
---

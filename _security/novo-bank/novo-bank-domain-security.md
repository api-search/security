---
api_specs:
- filename: novo-bank-openapi.yml
  format: yaml
  label: Novo Accounts
  slug: novo-accounts
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novo-bank/openapi/_original/novo-bank-openapi.yml
- filename: novo-bank-openapi.yml
  format: yaml
  label: Novo Transactions
  slug: novo-transactions
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novo-bank/openapi/_original/novo-bank-openapi.yml
- filename: novo-bank-openapi.yml
  format: yaml
  label: Novo Payments
  slug: novo-payments
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novo-bank/openapi/_original/novo-bank-openapi.yml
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
  domain: novo.co
  mta_sts: false
  mx: 10
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - docusign
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 23 18:16:16 2027 GMT
  host: www.novo.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 11:23:21 2027 GMT
  host: novo.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Novo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Novo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Novo
provider_slug: novo-bank
slug: novo-bank-domain-security
source_filename: novo-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.novo.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 18:16:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: novo.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 11:23:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: novo.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 10\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/novo-bank/security/novo-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Banking
- Business Banking
- Fintech
- Small Business
- Freelancers
- Payments
---

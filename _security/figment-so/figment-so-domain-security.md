---
api_specs:
- filename: figment-so-account-api-openapi.yml
  format: yaml
  label: Figment Account API
  slug: figment-so-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-account-api-openapi.yml
- filename: figment-so-accounts-api-openapi.yml
  format: yaml
  label: Figment Accounts API
  slug: figment-so-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-accounts-api-openapi.yml
- filename: figment-so-credit-api-openapi.yml
  format: yaml
  label: Figment Credit API
  slug: figment-so-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-credit-api-openapi.yml
- filename: figment-so-feedback-api-openapi.yml
  format: yaml
  label: Figment Feedback API
  slug: figment-so-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-feedback-api-openapi.yml
- filename: figment-so-macs-api-openapi.yml
  format: yaml
  label: Figment Macs API
  slug: figment-so-macs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-macs-api-openapi.yml
- filename: figment-so-offer-api-openapi.yml
  format: yaml
  label: Figment Offer API
  slug: figment-so-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-offer-api-openapi.yml
- filename: figment-so-ssh-keys-api-openapi.yml
  format: yaml
  label: Figment Ssh Keys API
  slug: figment-so-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-ssh-keys-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: figment.so
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 25 22:13:16 2027 GMT
  host: figment.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Figment Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Figment, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Figment
provider_slug: figment-so
slug: figment-so-domain-security
source_filename: figment-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: figment.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 22:13:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: figment.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/figment-so/security/figment-so-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud
- macOS
- Virtual Machines
- iOS CI
- AI Agents
---

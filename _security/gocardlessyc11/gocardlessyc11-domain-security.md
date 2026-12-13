---
api_specs:
- filename: gocardlessyc11-api-reference-openapi-generated.yml
  format: yaml
  label: GoCardless API Reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardlessyc11/openapi/_ae-authored/gocardlessyc11-api-reference-openapi-generated.yml
- filename: gocardlessyc11-bank-account-data-openapi-generated.yml
  format: yaml
  label: GoCardless Overview API
  slug: bank-account-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gocardlessyc11/openapi/_ae-authored/gocardlessyc11-bank-account-data-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:core-infrastructure-ext@gocardless.com"
  - 0 issue "actalis.it"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "entrust.net"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: gocardless.com
  spf: true
hosts:
- cert_expires: Feb 20 18:38:59 2027 GMT
  host: gocardless.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GoCardless Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoCardless, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GoCardless
provider_slug: gocardlessyc11
slug: gocardlessyc11-domain-security
source_filename: gocardlessyc11-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gocardless.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:38:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: gocardless.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:core-infrastructure-ext@gocardless.com\"\n  - 0 issue \"actalis.it\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"entrust.net\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gocardlessyc11/security/gocardlessyc11-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Direct Debit
- Recurring Payments
---

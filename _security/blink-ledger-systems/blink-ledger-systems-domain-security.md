---
api_specs:
- filename: blink-ledger-systems-authentication-api-openapi.yml
  format: yaml
  label: Blink Ledger Systems Authentication API
  slug: blink-ledger-systems-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink-ledger-systems/openapi/blink-ledger-systems-authentication-api-openapi.yml
- filename: blink-ledger-systems-oauth-applications-api-openapi.yml
  format: yaml
  label: Blink Ledger Systems OAuth Applications API
  slug: blink-ledger-systems-oauth-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink-ledger-systems/openapi/blink-ledger-systems-oauth-applications-api-openapi.yml
- filename: blink-ledger-systems-users-api-openapi.yml
  format: yaml
  label: Blink Ledger Systems Users API
  slug: blink-ledger-systems-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink-ledger-systems/openapi/blink-ledger-systems-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blink.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: blink.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: docs.blink.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: api.blink.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blink Ledger Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blink Ledger Systems, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Blink Ledger Systems
provider_slug: blink-ledger-systems
slug: blink-ledger-systems-domain-security
source_filename: blink-ledger-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blink.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: false\n- host: docs.blink.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: false\n- host: api.blink.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: blink.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blink-ledger-systems/security/blink-ledger-systems-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Infrastructure
- Payments
- Identity
- Authentication
- Publishing
- Media
- Subscription
- Donations
- Micropayments
- Paywall
- Webhook
---

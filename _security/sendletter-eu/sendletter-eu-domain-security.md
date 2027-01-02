---
api_specs:
- filename: sendletter-eu-addresses-api-openapi.yml
  format: yaml
  label: SendLetter Addresses API
  slug: sendletter-eu-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-addresses-api-openapi.yml
- filename: sendletter-eu-invoices-api-openapi.yml
  format: yaml
  label: SendLetter Invoices API
  slug: sendletter-eu-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-invoices-api-openapi.yml
- filename: sendletter-eu-letters-api-openapi.yml
  format: yaml
  label: SendLetter Letters API
  slug: sendletter-eu-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-letters-api-openapi.yml
- filename: sendletter-eu-pricing-api-openapi.yml
  format: yaml
  label: SendLetter Pricing API
  slug: sendletter-eu-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-pricing-api-openapi.yml
- filename: sendletter-eu-webhooks-api-openapi.yml
  format: yaml
  label: SendLetter Webhooks API
  slug: sendletter-eu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sendletter.eu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 17:31:52 2027 GMT
  host: sendletter.eu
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
name: SendLetter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SendLetter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SendLetter
provider_slug: sendletter-eu
slug: sendletter-eu-domain-security
source_filename: sendletter-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendletter.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:31:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sendletter.eu\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendletter-eu/security/sendletter-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Online Service
- Letter
- Europe
---

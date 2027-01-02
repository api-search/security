---
api_specs:
- filename: vardic-dev-account-api-openapi.yml
  format: yaml
  label: Vardic Account API
  slug: vardic-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-account-api-openapi.yml
- filename: vardic-dev-companies-api-openapi.yml
  format: yaml
  label: Vardic Companies API
  slug: vardic-dev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-companies-api-openapi.yml
- filename: vardic-dev-fuel-api-openapi.yml
  format: yaml
  label: Vardic Fuel API
  slug: vardic-dev-fuel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-fuel-api-openapi.yml
- filename: vardic-dev-postcodes-api-openapi.yml
  format: yaml
  label: Vardic Postcodes API
  slug: vardic-dev-postcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-postcodes-api-openapi.yml
- filename: vardic-dev-sanctions-api-openapi.yml
  format: yaml
  label: Vardic Sanctions API
  slug: vardic-dev-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-sanctions-api-openapi.yml
- filename: vardic-dev-vat-api-openapi.yml
  format: yaml
  label: Vardic VAT API
  slug: vardic-dev-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-vat-api-openapi.yml
- filename: vardic-dev-vehicles-api-openapi.yml
  format: yaml
  label: Vardic Vehicles API
  slug: vardic-dev-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-vehicles-api-openapi.yml
- filename: vardic-dev-watches-api-openapi.yml
  format: yaml
  label: Vardic Watches API
  slug: vardic-dev-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-watches-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:info@vardic.dev"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vardic.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 27 12:42:02 2027 GMT
  host: vardic.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 12:42:02 2027 GMT
  host: api.vardic.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vardic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vardic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vardic
provider_slug: vardic-dev
slug: vardic-dev-domain-security
source_filename: vardic-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vardic.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:42:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vardic.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:42:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vardic.dev\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:info@vardic.dev\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vardic-dev/security/vardic-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- United Kingdom
- Vehicle Data
- Company Info
- Sanctions
---

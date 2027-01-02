---
api_specs:
- filename: merxprotocol-eu-company-api-openapi.yml
  format: yaml
  label: Merx Company API
  slug: merxprotocol-eu-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merxprotocol-eu/openapi/merxprotocol-eu-company-api-openapi.yml
- filename: merxprotocol-eu-discovery-api-openapi.yml
  format: yaml
  label: Merx Discovery API
  slug: merxprotocol-eu-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merxprotocol-eu/openapi/merxprotocol-eu-discovery-api-openapi.yml
- filename: merxprotocol-eu-legal-api-openapi.yml
  format: yaml
  label: Merx Legal API
  slug: merxprotocol-eu-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merxprotocol-eu/openapi/merxprotocol-eu-legal-api-openapi.yml
- filename: merxprotocol-eu-vat-api-openapi.yml
  format: yaml
  label: Merx VAT API
  slug: merxprotocol-eu-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merxprotocol-eu/openapi/merxprotocol-eu-vat-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: merxprotocol.eu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 21:44:08 2027 GMT
  host: merxprotocol.eu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 08:13:51 2027 GMT
  host: api.merxprotocol.eu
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
name: Merx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Merx, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Merx
provider_slug: merxprotocol-eu
slug: merxprotocol-eu-domain-security
source_filename: merxprotocol-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: merxprotocol.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 21:44:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.merxprotocol.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 08:13:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: merxprotocol.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/merxprotocol-eu/security/merxprotocol-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Agentic Commerce
- European Services
- Directory
---

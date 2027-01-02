---
api_specs:
- filename: fieldstub-com-links-api-openapi.yml
  format: yaml
  label: Fieldstub Links API
  slug: fieldstub-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldstub-com/openapi/fieldstub-com-links-api-openapi.yml
- filename: fieldstub-com-projects-api-openapi.yml
  format: yaml
  label: Fieldstub Projects API
  slug: fieldstub-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldstub-com/openapi/fieldstub-com-projects-api-openapi.yml
- filename: fieldstub-com-tickets-api-openapi.yml
  format: yaml
  label: Fieldstub Tickets API
  slug: fieldstub-com-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldstub-com/openapi/fieldstub-com-tickets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fieldstub.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 00:15:31 2027 GMT
  host: fieldstub.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 14:10:55 2027 GMT
  host: app.fieldstub.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fieldstub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fieldstub, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fieldstub
provider_slug: fieldstub-com
slug: fieldstub-com-domain-security
source_filename: fieldstub-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fieldstub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:15:31 2027 GMT\n  hsts: false\n- host: app.fieldstub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 14:10:55 2027 GMT\n  hsts: null\ndomains:\n- domain: fieldstub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fieldstub-com/security/fieldstub-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Construction
- Field Service Management
- Procore Integration
- Time and Materials
- No-Login
---

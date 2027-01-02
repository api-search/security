---
api_specs:
- filename: tano-brand-signups-api-openapi.yml
  format: yaml
  label: Tano Brand Signups API
  slug: tano-brand-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tano/openapi/tano-brand-signups-api-openapi.yml
- filename: tano-contact-api-openapi.yml
  format: yaml
  label: Tano Contact API
  slug: tano-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tano/openapi/tano-contact-api-openapi.yml
- filename: tano-creator-signups-api-openapi.yml
  format: yaml
  label: Tano Creator Signups API
  slug: tano-creator-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tano/openapi/tano-creator-signups-api-openapi.yml
- filename: tano-discovery-api-openapi.yml
  format: yaml
  label: Tano Discovery API
  slug: tano-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tano/openapi/tano-discovery-api-openapi.yml
- filename: tano-events-api-openapi.yml
  format: yaml
  label: Tano Events API
  slug: tano-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tano/openapi/tano-events-api-openapi.yml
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
  domain: tano.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 13:26:34 2027 GMT
  host: tano.ai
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
name: Tano Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tano, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tano
provider_slug: tano
slug: tano-domain-security
source_filename: tano-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tano.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 13:26:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tano.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tano/security/tano-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- A2A
---

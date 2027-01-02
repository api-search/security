---
api_specs:
- filename: harktech-co-uk-agent-api-openapi.yml
  format: yaml
  label: Hark Tech Agent API
  slug: harktech-co-uk-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-agent-api-openapi.yml
- filename: harktech-co-uk-models-api-openapi.yml
  format: yaml
  label: Hark Tech Models API
  slug: harktech-co-uk-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-models-api-openapi.yml
- filename: harktech-co-uk-quote-api-openapi.yml
  format: yaml
  label: Hark Tech Quote API
  slug: harktech-co-uk-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-quote-api-openapi.yml
- filename: harktech-co-uk-repair-service-info-api-openapi.yml
  format: yaml
  label: Hark Tech Repair Service Info API
  slug: harktech-co-uk-repair-service-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-repair-service-info-api-openapi.yml
- filename: harktech-co-uk-repair-services-api-openapi.yml
  format: yaml
  label: Hark Tech Repair Services API
  slug: harktech-co-uk-repair-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-repair-services-api-openapi.yml
- filename: harktech-co-uk-service-info-api-openapi.yml
  format: yaml
  label: Hark Tech Service Info API
  slug: harktech-co-uk-service-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harktech-co-uk/openapi/harktech-co-uk-service-info-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: harktech.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 05:18:12 2027 GMT
  host: harktech.co.uk
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hark Tech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hark Tech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Hark Tech
provider_slug: harktech-co-uk
slug: harktech-co-uk-domain-security
source_filename: harktech-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: harktech.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:18:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: harktech.co.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/harktech-co-uk/security/harktech-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- 3D Printing
- Electronics Repair
- Mail-in Service
- United Kingdom
- Custom Manufacturing
---

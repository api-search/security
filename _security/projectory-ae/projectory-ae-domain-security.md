---
api_specs:
- filename: projectory-ae-health-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Health API
  slug: projectory-ae-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-health-api-openapi.yml
- filename: projectory-ae-openapi-json-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Openapi.json API
  slug: projectory-ae-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-openapi-json-api-openapi.yml
- filename: projectory-ae-projectory-public-api-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Projectory Public API
  slug: projectory-ae-projectory-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-projectory-public-api-api-openapi.yml
- filename: projectory-ae-projects-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Projects API
  slug: projectory-ae-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-projects-api-openapi.yml
- filename: projectory-ae-ready-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Ready API
  slug: projectory-ae-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-ready-api-openapi.yml
- filename: projectory-ae-robots-txt-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Robots.txt API
  slug: projectory-ae-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-robots-txt-api-openapi.yml
- filename: projectory-ae-transactions-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Transactions API
  slug: projectory-ae-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-transactions-api-openapi.yml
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
  domain: projectory.ae
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 09:24:35 2027 GMT
  host: projectory.ae
  hsts: false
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
- host: api.projectory.ae
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Projectory Portal L.L.C Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Projectory Portal L.L.C, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Projectory Portal L.L.C
provider_slug: projectory-ae
slug: projectory-ae-domain-security
source_filename: projectory-ae-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: projectory.ae\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:24:35 2027 GMT\n  hsts: false\n- host: api.projectory.ae\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: projectory.ae\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/projectory-ae/security/projectory-ae-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Real Estate
- Property Listings
- United Arab Emirates
- Off-Plan
- Marketplace
---

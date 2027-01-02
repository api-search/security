---
api_specs:
- filename: nubela-company-api-api-openapi.yml
  format: yaml
  label: NinjaPear Company API
  slug: nubela-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-company-api-api-openapi.yml
- filename: nubela-competitor-api-api-openapi.yml
  format: yaml
  label: NinjaPear Competitor API
  slug: nubela-competitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-competitor-api-api-openapi.yml
- filename: nubela-customer-api-api-openapi.yml
  format: yaml
  label: NinjaPear Customer API
  slug: nubela-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-customer-api-api-openapi.yml
- filename: nubela-employee-api-api-openapi.yml
  format: yaml
  label: NinjaPear Employee API
  slug: nubela-employee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-employee-api-api-openapi.yml
- filename: nubela-product-api-api-openapi.yml
  format: yaml
  label: NinjaPear Product API
  slug: nubela-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-product-api-api-openapi.yml
- filename: nubela-monitor-api-api-openapi.yml
  format: yaml
  label: NinjaPear Monitor API
  slug: nubela-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-monitor-api-api-openapi.yml
- filename: nubela-contact-api-api-openapi.yml
  format: yaml
  label: NinjaPear Contact API
  slug: nubela-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-contact-api-api-openapi.yml
- filename: nubela-meta-api-api-openapi.yml
  format: yaml
  label: NinjaPear Meta API
  slug: nubela-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-meta-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nubela.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
hosts:
- cert_expires: Mar  1 18:32:47 2027 GMT
  host: nubela.co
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
name: Nubela Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nubela, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nubela
provider_slug: nubela
slug: nubela-domain-security
source_filename: nubela-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nubela.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 18:32:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nubela.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nubela/security/nubela-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Companies
- Company Data
- Competitive Intelligence
- Data
- Data Enrichment
- Monitoring
- People
---

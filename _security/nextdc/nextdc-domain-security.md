---
api_specs:
- filename: nextdc-comments-api-openapi.yml
  format: yaml
  label: NEXTDC Comments API
  slug: nextdc-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-comments-api-openapi.yml
- filename: nextdc-discount-api-openapi.yml
  format: yaml
  label: NEXTDC Discount API
  slug: nextdc-discount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-discount-api-openapi.yml
- filename: nextdc-discounts-api-openapi.yml
  format: yaml
  label: NEXTDC Discounts API
  slug: nextdc-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-discounts-api-openapi.yml
- filename: nextdc-limitations-api-openapi.yml
  format: yaml
  label: NEXTDC Limitations API
  slug: nextdc-limitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-limitations-api-openapi.yml
- filename: nextdc-locations-api-openapi.yml
  format: yaml
  label: NEXTDC Locations API
  slug: nextdc-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-locations-api-openapi.yml
- filename: nextdc-pricepoints-api-openapi.yml
  format: yaml
  label: NEXTDC Pricepoints API
  slug: nextdc-pricepoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-pricepoints-api-openapi.yml
- filename: nextdc-quote-api-openapi.yml
  format: yaml
  label: NEXTDC Quote API
  slug: nextdc-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-quote-api-openapi.yml
- filename: nextdc-quotes-api-openapi.yml
  format: yaml
  label: NEXTDC Quotes API
  slug: nextdc-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-quotes-api-openapi.yml
- filename: nextdc-resource-api-openapi.yml
  format: yaml
  label: NEXTDC Resource API
  slug: nextdc-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-resource-api-openapi.yml
- filename: nextdc-resources-api-openapi.yml
  format: yaml
  label: NEXTDC Resources API
  slug: nextdc-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-resources-api-openapi.yml
- filename: nextdc-service-api-openapi.yml
  format: yaml
  label: NEXTDC Service API
  slug: nextdc-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-service-api-openapi.yml
- filename: nextdc-services-api-openapi.yml
  format: yaml
  label: NEXTDC Services API
  slug: nextdc-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-services-api-openapi.yml
- filename: nextdc-task-api-openapi.yml
  format: yaml
  label: NEXTDC Task API
  slug: nextdc-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-task-api-openapi.yml
- filename: nextdc-tasks-api-openapi.yml
  format: yaml
  label: NEXTDC Tasks API
  slug: nextdc-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextdc/openapi/nextdc-tasks-api-openapi.yml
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
  dnssec_validated: false
  domain: nextdc.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: axonvx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 17:26:20 2027 GMT
  host: www.nextdc.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: sandbox-api.axonvx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NEXTDC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NEXTDC, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: NEXTDC
provider_slug: nextdc
slug: nextdc-domain-security
source_filename: nextdc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nextdc.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 17:26:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sandbox-api.axonvx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nextdc.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: axonvx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nextdc/security/nextdc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Data Center
- Colocation
- Cloud Infrastructure
- Connectivity
- Artificial Intelligence
- Australia
---

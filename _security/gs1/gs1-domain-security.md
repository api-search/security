---
api_specs:
- filename: gs1-capture-api-openapi.yml
  format: yaml
  label: GS1 Capture API
  slug: gs1-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gs1/openapi/gs1-capture-api-openapi.yml
- filename: gs1-discovery-api-openapi.yml
  format: yaml
  label: GS1 Discovery API
  slug: gs1-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gs1/openapi/gs1-discovery-api-openapi.yml
- filename: gs1-events-api-openapi.yml
  format: yaml
  label: GS1 Events API
  slug: gs1-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gs1/openapi/gs1-events-api-openapi.yml
- filename: gs1-queries-api-openapi.yml
  format: yaml
  label: GS1 Queries API
  slug: gs1-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gs1/openapi/gs1-queries-api-openapi.yml
- filename: gs1-subscriptions-api-openapi.yml
  format: yaml
  label: GS1 Subscriptions API
  slug: gs1-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gs1/openapi/gs1-subscriptions-api-openapi.yml
- filename: gs1-top-level-api-openapi.yml
  format: yaml
  label: GS1 Top Level API
  slug: gs1-top-level-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gs1/openapi/gs1-top-level-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: gs1.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: www.gs1.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: ref.gs1.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: id.gs1.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GS1 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GS1, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: GS1
provider_slug: gs1
slug: gs1-domain-security
source_filename: gs1-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gs1.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: null\n- host: ref.gs1.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: false\n- host: id.gs1.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: gs1.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gs1/security/gs1-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Logistics
- Supply Chain
- Belgium
- Standards
- Track and Trace
- Traceability
- Identifiers
- Barcodes
- Freight Forwarding
- Retail
---

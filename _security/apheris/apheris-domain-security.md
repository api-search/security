---
api_specs:
- filename: apheris-apheris-api-api-openapi.yml
  format: yaml
  label: Apheris Apheris API
  slug: apheris-apheris-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apheris/openapi/apheris-apheris-api-api-openapi.yml
- filename: apheris-health-api-openapi.yml
  format: yaml
  label: Apheris Health API
  slug: apheris-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apheris/openapi/apheris-health-api-openapi.yml
- filename: apheris-predict-async-api-openapi.yml
  format: yaml
  label: Apheris Predict Async API
  slug: apheris-predict-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apheris/openapi/apheris-predict-async-api-openapi.yml
- filename: apheris-results-api-openapi.yml
  format: yaml
  label: Apheris Results API
  slug: apheris-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apheris/openapi/apheris-results-api-openapi.yml
- filename: apheris-schema-api-openapi.yml
  format: yaml
  label: Apheris Schema API
  slug: apheris-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apheris/openapi/apheris-schema-api-openapi.yml
- filename: apheris-ticket-api-openapi.yml
  format: yaml
  label: Apheris Ticket API
  slug: apheris-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apheris/openapi/apheris-ticket-api-openapi.yml
- filename: apheris-weights-api-openapi.yml
  format: yaml
  label: Apheris Weights API
  slug: apheris-weights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apheris/openapi/apheris-weights-api-openapi.yml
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
  domain: apheris.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - slack
hosts:
- cert_expires: Feb  6 17:55:21 2027 GMT
  host: www.apheris.com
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
name: Apheris Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apheris, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Apheris
provider_slug: apheris
slug: apheris-domain-security
source_filename: apheris-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apheris.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:55:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apheris.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apheris/security/apheris-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Drug Discovery
- Federated Learning
- Biotechnology
---

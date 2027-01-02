---
api_specs:
- filename: ciq-agent-api-openapi.yml
  format: yaml
  label: CIQ Agent API
  slug: ciq-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciq/openapi/ciq-agent-api-openapi.yml
- filename: ciq-ciq-api-api-openapi.yml
  format: yaml
  label: CIQ CIQ API
  slug: ciq-ciq-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciq/openapi/ciq-ciq-api-api-openapi.yml
- filename: ciq-data-api-openapi.yml
  format: yaml
  label: CIQ Data API
  slug: ciq-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciq/openapi/ciq-data-api-openapi.yml
- filename: ciq-dlv2-api-openapi.yml
  format: yaml
  label: CIQ Dlv2 API
  slug: ciq-dlv2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciq/openapi/ciq-dlv2-api-openapi.yml
- filename: ciq-models-api-openapi.yml
  format: yaml
  label: CIQ Models API
  slug: ciq-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciq/openapi/ciq-models-api-openapi.yml
- filename: ciq-path-api-openapi.yml
  format: yaml
  label: CIQ Path API
  slug: ciq-path-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciq/openapi/ciq-path-api-openapi.yml
- filename: ciq-sources-api-openapi.yml
  format: yaml
  label: CIQ Sources API
  slug: ciq-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciq/openapi/ciq-sources-api-openapi.yml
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
  domain: ciq.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Jan 25 07:23:58 2027 GMT
  host: ciq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 06:23:42 2027 GMT
  host: docs.ciq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 05:16:25 2027 GMT
  host: depot.ciq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CIQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CIQ, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CIQ
provider_slug: ciq
slug: ciq-domain-security
source_filename: ciq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ciq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:23:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ciq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 06:23:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: depot.ciq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:16:25 2027 GMT\n  hsts: null\ndomains:\n- domain: ciq.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n\
  \  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ciq/security/ciq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Infrastructure
- Open Source
- Enterprise
- Cloud
---

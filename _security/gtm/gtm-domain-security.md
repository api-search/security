---
api_specs:
- filename: gtm-agent-api-v1-api-openapi.yml
  format: yaml
  label: Agent API
  slug: agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtm/openapi/gtm-agent-api-v1-api-openapi.yml
- filename: gtm-copilot-api-v1-api-openapi.yml
  format: yaml
  label: Copilot API
  slug: copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtm/openapi/gtm-copilot-api-v1-api-openapi.yml
- filename: gtm-data-api-v1-api-openapi.yml
  format: yaml
  label: Data API
  slug: data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtm/openapi/gtm-data-api-v1-api-openapi.yml
- filename: gtm-data-quality-api-v1-api-openapi.yml
  format: yaml
  label: Data Quality API
  slug: data-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtm/openapi/gtm-data-quality-api-v1-api-openapi.yml
- filename: gtm-studio-api-v1-api-openapi.yml
  format: yaml
  label: Studio API
  slug: studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtm/openapi/gtm-studio-api-v1-api-openapi.yml
- filename: gtm-marketing-api-v1-api-openapi.yml
  format: yaml
  label: Marketing API
  slug: marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtm/openapi/gtm-marketing-api-v1-api-openapi.yml
- filename: gtm-platform-api-v1-api-openapi.yml
  format: yaml
  label: Platform API
  slug: platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtm/openapi/gtm-platform-api-v1-api-openapi.yml
- filename: gtm-vertical-datasets-api-v1-api-openapi.yml
  format: yaml
  label: Vertical Datasets API
  slug: vertical-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtm/openapi/gtm-vertical-datasets-api-v1-api-openapi.yml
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
  domain: gtm.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 16:49:01 2027 GMT
  host: gtm.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 17:53:00 2027 GMT
  host: docs.gtm.ai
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
- host: api.gtm.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ZoomInfo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZoomInfo, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ZoomInfo
provider_slug: gtm
slug: gtm-domain-security
source_filename: gtm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gtm.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:49:01 2027 GMT\n  hsts: false\n- host: docs.gtm.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:53:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.gtm.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: gtm.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gtm/security/gtm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- B2B
- Data
- Sales
---

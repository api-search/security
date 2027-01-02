---
api_specs:
- filename: vergesense-buildings-api-openapi.yml
  format: yaml
  label: VergeSense Buildings API
  slug: vergesense-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vergesense/openapi/vergesense-buildings-api-openapi.yml
- filename: vergesense-hardware-api-openapi.yml
  format: yaml
  label: VergeSense Hardware API
  slug: vergesense-hardware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vergesense/openapi/vergesense-hardware-api-openapi.yml
- filename: vergesense-metrics-api-openapi.yml
  format: yaml
  label: VergeSense Metrics API
  slug: vergesense-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vergesense/openapi/vergesense-metrics-api-openapi.yml
- filename: vergesense-predict-api-openapi.yml
  format: yaml
  label: VergeSense Predict API
  slug: vergesense-predict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vergesense/openapi/vergesense-predict-api-openapi.yml
- filename: vergesense-sensors-api-openapi.yml
  format: yaml
  label: VergeSense Sensors API
  slug: vergesense-sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vergesense/openapi/vergesense-sensors-api-openapi.yml
- filename: vergesense-spaces-api-openapi.yml
  format: yaml
  label: VergeSense Spaces API
  slug: vergesense-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vergesense/openapi/vergesense-spaces-api-openapi.yml
- filename: vergesense-webhooks-api-openapi.yml
  format: yaml
  label: VergeSense Webhooks API
  slug: vergesense-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vergesense/openapi/vergesense-webhooks-api-openapi.yml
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
  domain: vergesense.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 13 20:32:56 2027 GMT
  host: www.vergesense.com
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
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: vergesense.readme.io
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
- cert_expires: Feb 11 19:02:20 2027 GMT
  host: api.vergesense.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VergeSense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VergeSense, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: VergeSense
provider_slug: vergesense
slug: vergesense-domain-security
source_filename: vergesense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vergesense.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:32:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: vergesense.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vergesense.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 19:02:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vergesense.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\
  \ []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vergesense/security/vergesense-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Occupancy Intelligence
- Workplace Analytics
- Corporate Real Estate
- PropTech
- IoT Sensors
- Building Data
- Space Utilization
- Facilities Management
- Smart Buildings
- Webhook
- MCP
- JSON:API
---

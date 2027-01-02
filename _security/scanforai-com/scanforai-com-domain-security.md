---
api_specs:
- filename: scanforai-com-classes-api-openapi.yml
  format: yaml
  label: ScanForAI Classes API
  slug: scanforai-com-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-classes-api-openapi.yml
- filename: scanforai-com-classes-public-api-openapi.yml
  format: yaml
  label: ScanForAI Classes Public API
  slug: scanforai-com-classes-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-classes-public-api-openapi.yml
- filename: scanforai-com-cleanup-api-openapi.yml
  format: yaml
  label: ScanForAI Cleanup API
  slug: scanforai-com-cleanup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-cleanup-api-openapi.yml
- filename: scanforai-com-feedback-api-openapi.yml
  format: yaml
  label: ScanForAI Feedback API
  slug: scanforai-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-feedback-api-openapi.yml
- filename: scanforai-com-health-api-openapi.yml
  format: yaml
  label: ScanForAI Health API
  slug: scanforai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-health-api-openapi.yml
- filename: scanforai-com-injection-api-openapi.yml
  format: yaml
  label: ScanForAI Injection API
  slug: scanforai-com-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-injection-api-openapi.yml
- filename: scanforai-com-ratings-api-openapi.yml
  format: yaml
  label: ScanForAI Ratings API
  slug: scanforai-com-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-ratings-api-openapi.yml
- filename: scanforai-com-report-api-openapi.yml
  format: yaml
  label: ScanForAI Report API
  slug: scanforai-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-report-api-openapi.yml
- filename: scanforai-com-scan-api-openapi.yml
  format: yaml
  label: ScanForAI Scan API
  slug: scanforai-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-scan-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: scanforai.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: scanforai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 31 20:36:42 2027 GMT
  host: scanforai.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ScanForAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScanForAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ScanForAI
provider_slug: scanforai-com
slug: scanforai-com-domain-security
source_filename: scanforai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scanforai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 20:36:42 2027 GMT\n  hsts: false\ndomains:\n- domain: scanforai.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: scanforai.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/scanforai-com/security/scanforai-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- AI Detection
- Text Analysis
- Privacy-Focused
- Multi-language
---

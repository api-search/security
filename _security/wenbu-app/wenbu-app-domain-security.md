---
api_specs:
- filename: wenbu-app-agent-api-openapi.yml
  format: yaml
  label: Wenbu Agent API
  slug: wenbu-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-agent-api-openapi.yml
- filename: wenbu-app-bazi-api-openapi.yml
  format: yaml
  label: Wenbu Bazi API
  slug: wenbu-app-bazi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-bazi-api-openapi.yml
- filename: wenbu-app-capabilities-api-openapi.yml
  format: yaml
  label: Wenbu Capabilities API
  slug: wenbu-app-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-capabilities-api-openapi.yml
- filename: wenbu-app-daily-api-openapi.yml
  format: yaml
  label: Wenbu Daily API
  slug: wenbu-app-daily-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-daily-api-openapi.yml
- filename: wenbu-app-feedback-api-openapi.yml
  format: yaml
  label: Wenbu Feedback API
  slug: wenbu-app-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-feedback-api-openapi.yml
- filename: wenbu-app-iching-api-openapi.yml
  format: yaml
  label: Wenbu Iching API
  slug: wenbu-app-iching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-iching-api-openapi.yml
- filename: wenbu-app-interpret-api-openapi.yml
  format: yaml
  label: Wenbu Interpret API
  slug: wenbu-app-interpret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-interpret-api-openapi.yml
- filename: wenbu-app-tarot-api-openapi.yml
  format: yaml
  label: Wenbu Tarot API
  slug: wenbu-app-tarot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-tarot-api-openapi.yml
- filename: wenbu-app-ziwei-api-openapi.yml
  format: yaml
  label: Wenbu Ziwei API
  slug: wenbu-app-ziwei-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wenbu-app/openapi/wenbu-app-ziwei-api-openapi.yml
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
  domain: wenbu.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 15:32:38 2027 GMT
  host: wenbu.app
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
name: Wenbu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wenbu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wenbu
provider_slug: wenbu-app
slug: wenbu-app-domain-security
source_filename: wenbu-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wenbu.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 15:32:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wenbu.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wenbu-app/security/wenbu-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Astrology
- Divination
- Artificial Intelligence
- Chinese Culture
---

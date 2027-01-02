---
api_specs:
- filename: trysonar-app-ad-spy-api-openapi.yml
  format: yaml
  label: Sonar Ad Spy API
  slug: trysonar-app-ad-spy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-ad-spy-api-openapi.yml
- filename: trysonar-app-apps-api-openapi.yml
  format: yaml
  label: Sonar Apps API
  slug: trysonar-app-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-apps-api-openapi.yml
- filename: trysonar-app-charts-api-openapi.yml
  format: yaml
  label: Sonar Charts API
  slug: trysonar-app-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-charts-api-openapi.yml
- filename: trysonar-app-keywords-api-openapi.yml
  format: yaml
  label: Sonar Keywords API
  slug: trysonar-app-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-keywords-api-openapi.yml
- filename: trysonar-app-screenshots-api-openapi.yml
  format: yaml
  label: Sonar Screenshots API
  slug: trysonar-app-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-screenshots-api-openapi.yml
- filename: trysonar-app-workspace-api-openapi.yml
  format: yaml
  label: Sonar Workspace API
  slug: trysonar-app-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-workspace-api-openapi.yml
- filename: trysonar-app-write-api-openapi.yml
  format: yaml
  label: Sonar Write API
  slug: trysonar-app-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trysonar-app/openapi/trysonar-app-write-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: trysonar.app
    published: true
  dnssec: true
  dnssec_validated: true
  domain: trysonar.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 14:29:06 2027 GMT
  host: trysonar.app
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 23 21:15:25 2027 GMT
  host: api.trysonar.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sonar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sonar, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Sonar
provider_slug: trysonar-app
slug: trysonar-app-domain-security
source_filename: trysonar-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trysonar.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 14:29:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.trysonar.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 21:15:25 2027 GMT\n  hsts: null\ndomains:\n- domain: trysonar.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: trysonar.app\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/trysonar-app/security/trysonar-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- ASO
- Mobile
- SEO
- Analytics
- Artificial Intelligence
---

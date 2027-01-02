---
api_specs:
- filename: function-health-openapi.yml
  format: yaml
  label: Function Health Member Dashboard
  slug: function-health-member-dashboard
  spec_type: OpenAPI
  url: https://artifacts.apis.io/function-health/openapi/_original/function-health-openapi.yml
- filename: function-health-openapi.yml
  format: yaml
  label: Function Health Results Export
  slug: function-health-results-export
  spec_type: OpenAPI
  url: https://artifacts.apis.io/function-health/openapi/_original/function-health-openapi.yml
- filename: function-health-openapi.yml
  format: yaml
  label: Function Health Connected Apps
  slug: function-health-connected-apps
  spec_type: OpenAPI
  url: https://artifacts.apis.io/function-health/openapi/_original/function-health-openapi.yml
- filename: function-health-openapi.yml
  format: yaml
  label: Function Health ChatGPT App
  slug: function-health-chatgpt-app
  spec_type: OpenAPI
  url: https://artifacts.apis.io/function-health/openapi/_original/function-health-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: functionhealth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar 13 15:01:54 2027 GMT
  host: www.functionhealth.com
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
- cert_expires: Mar 13 15:01:54 2027 GMT
  host: my.functionhealth.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Function Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Function Health, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Function Health
provider_slug: function-health
slug: function-health-domain-security
source_filename: function-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.functionhealth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:01:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: my.functionhealth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:01:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: functionhealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/function-health/security/function-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Longevity
- Lab Testing
- Biomarkers
- Preventive Health
- Consumer Health
---

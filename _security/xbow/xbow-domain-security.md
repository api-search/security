---
api_specs:
- filename: xbow-assessments-api-openapi.yml
  format: yaml
  label: Xbow Assessments API
  slug: xbow-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-assessments-api-openapi.yml
- filename: xbow-assets-api-openapi.yml
  format: yaml
  label: Xbow Assets API
  slug: xbow-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-assets-api-openapi.yml
- filename: xbow-findings-api-openapi.yml
  format: yaml
  label: Xbow Findings API
  slug: xbow-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-findings-api-openapi.yml
- filename: xbow-lightspeed-api-openapi.yml
  format: yaml
  label: Xbow Lightspeed API
  slug: xbow-lightspeed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-lightspeed-api-openapi.yml
- filename: xbow-meta-api-openapi.yml
  format: yaml
  label: Xbow Meta API
  slug: xbow-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-meta-api-openapi.yml
- filename: xbow-organizations-api-openapi.yml
  format: yaml
  label: Xbow Organizations API
  slug: xbow-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-organizations-api-openapi.yml
- filename: xbow-reports-api-openapi.yml
  format: yaml
  label: Xbow Reports API
  slug: xbow-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-reports-api-openapi.yml
- filename: xbow-resources-api-openapi.yml
  format: yaml
  label: Xbow Resources API
  slug: xbow-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-resources-api-openapi.yml
- filename: xbow-webhooks-api-openapi.yml
  format: yaml
  label: Xbow Webhooks API
  slug: xbow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-webhooks-api-openapi.yml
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
  domain: xbow.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Jan 23 11:32:44 2027 GMT
  host: xbow.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 11:12:44 2027 GMT
  host: docs.xbow.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 15:58:52 2027 GMT
  host: console.xbow.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Xbow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xbow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Xbow
provider_slug: xbow
slug: xbow-domain-security
source_filename: xbow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xbow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 11:32:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.xbow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 11:12:44 2027 GMT\n  hsts: false\n- host: console.xbow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 15:58:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xbow.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xbow/security/xbow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Penetration Testing
- Offensive Security
- Artificial Intelligence
- Vulnerability Management
- Cybersecurity
- Application Security
---

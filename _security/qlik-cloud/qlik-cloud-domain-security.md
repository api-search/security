---
api_specs:
- filename: qlik-cloud-api-keys-api-openapi.yml
  format: yaml
  label: Qlik Cloud Api Keys API
  slug: qlik-cloud-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlik-cloud/openapi/qlik-cloud-api-keys-api-openapi.yml
- filename: qlik-cloud-apps-api-openapi.yml
  format: yaml
  label: Qlik Cloud Apps API
  slug: qlik-cloud-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlik-cloud/openapi/qlik-cloud-apps-api-openapi.yml
- filename: qlik-cloud-csrf-token-api-openapi.yml
  format: yaml
  label: Qlik Cloud Csrf Token API
  slug: qlik-cloud-csrf-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlik-cloud/openapi/qlik-cloud-csrf-token-api-openapi.yml
- filename: qlik-cloud-spaces-api-openapi.yml
  format: yaml
  label: Qlik Cloud Spaces API
  slug: qlik-cloud-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlik-cloud/openapi/qlik-cloud-spaces-api-openapi.yml
- filename: qlik-cloud-users-api-openapi.yml
  format: yaml
  label: Qlik Cloud Users API
  slug: qlik-cloud-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlik-cloud/openapi/qlik-cloud-users-api-openapi.yml
- filename: qlik-cloud-webhooks-api-openapi.yml
  format: yaml
  label: Qlik Cloud Webhooks API
  slug: qlik-cloud-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlik-cloud/openapi/qlik-cloud-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: qlik.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: qlik.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - miro
hosts:
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: qlik.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 14:23:54 2027 GMT
  host: www.qlik.com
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
- host: your-tenant.region.qlikcloud.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Qlik Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qlik Cloud, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Qlik Cloud
provider_slug: qlik-cloud
slug: qlik-cloud-domain-security
source_filename: qlik-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qlik.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: false\n- host: www.qlik.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:23:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: your-tenant.region.qlikcloud.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: qlik.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: qlik.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qlik-cloud/security/qlik-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Analytics
- Business Intelligence
- Cloud
- Data Integration
- Software-as-a-Service
- Visualization
- Data Visualization
---

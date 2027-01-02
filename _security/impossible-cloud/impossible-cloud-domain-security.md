---
api_specs:
- filename: impossible-cloud-distributors-api-openapi.yml
  format: yaml
  label: Impossible Cloud Distributors API
  slug: impossible-cloud-distributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impossible-cloud/openapi/impossible-cloud-distributors-api-openapi.yml
- filename: impossible-cloud-integrations-api-openapi.yml
  format: yaml
  label: Impossible Cloud Integrations API
  slug: impossible-cloud-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impossible-cloud/openapi/impossible-cloud-integrations-api-openapi.yml
- filename: impossible-cloud-partners-api-openapi.yml
  format: yaml
  label: Impossible Cloud Partners API
  slug: impossible-cloud-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impossible-cloud/openapi/impossible-cloud-partners-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: impossiblecloud.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 24 16:26:34 2027 GMT
  host: www.impossiblecloud.com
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
- cert_expires: Mar  6 11:45:18 2027 GMT
  host: docs.impossiblecloud.com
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
- cert_expires: Mar  1 22:59:50 2027 GMT
  host: api.partner.impossiblecloud.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Impossible Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Impossible Cloud, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Impossible Cloud
provider_slug: impossible-cloud
slug: impossible-cloud-domain-security
source_filename: impossible-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.impossiblecloud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 16:26:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.impossiblecloud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:45:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.partner.impossiblecloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 22:59:50 2027 GMT\n  hsts: null\ndomains:\n- domain: impossiblecloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n \
  \ - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/impossible-cloud/security/impossible-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud
- Object Storage
- S3
- Storage
- Infrastructure
- GPU
- AI Infrastructure
- Data Sovereignty
- Europe
- GDPR
- Partner API
---

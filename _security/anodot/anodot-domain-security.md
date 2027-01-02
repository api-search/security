---
api_specs:
- filename: anodot-access-token-api-openapi.yml
  format: yaml
  label: Anodot Access Token API
  slug: anodot-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anodot/openapi/anodot-access-token-api-openapi.yml
- filename: anodot-alert-actions-api-openapi.yml
  format: yaml
  label: Anodot Alert Actions API
  slug: anodot-alert-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anodot/openapi/anodot-alert-actions-api-openapi.yml
- filename: anodot-alerts-api-openapi.yml
  format: yaml
  label: Anodot Alerts API
  slug: anodot-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anodot/openapi/anodot-alerts-api-openapi.yml
- filename: anodot-anomalies-api-openapi.yml
  format: yaml
  label: Anodot Anomalies API
  slug: anodot-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anodot/openapi/anodot-anomalies-api-openapi.yml
- filename: anodot-customers-api-openapi.yml
  format: yaml
  label: Anodot Customers API
  slug: anodot-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anodot/openapi/anodot-customers-api-openapi.yml
- filename: anodot-forecast-api-openapi.yml
  format: yaml
  label: Anodot Forecast API
  slug: anodot-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anodot/openapi/anodot-forecast-api-openapi.yml
- filename: anodot-groups-api-openapi.yml
  format: yaml
  label: Anodot Groups API
  slug: anodot-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anodot/openapi/anodot-groups-api-openapi.yml
- filename: anodot-users-api-openapi.yml
  format: yaml
  label: Anodot Users API
  slug: anodot-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anodot/openapi/anodot-users-api-openapi.yml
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
  domain: anodot.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 10:53:03 2027 GMT
  host: www.anodot.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: cloudcost.anodot.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: docs.anodot.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Anodot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anodot, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Anodot
provider_slug: anodot
slug: anodot-domain-security
source_filename: anodot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.anodot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:53:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cloudcost.anodot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.anodot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: anodot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anodot/security/anodot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Anomaly Detection
- Business Monitoring
- Cloud Cost Management
- FinOps
- Machine Learning
- Observability
---

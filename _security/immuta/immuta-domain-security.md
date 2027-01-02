---
api_specs:
- filename: immuta-access-request-api-openapi.yml
  format: yaml
  label: Immuta Access Request API
  slug: immuta-access-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immuta/openapi/immuta-access-request-api-openapi.yml
- filename: immuta-asset-api-openapi.yml
  format: yaml
  label: Immuta Asset API
  slug: immuta-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immuta/openapi/immuta-asset-api-openapi.yml
- filename: immuta-auth-api-openapi.yml
  format: yaml
  label: Immuta Auth API
  slug: immuta-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immuta/openapi/immuta-auth-api-openapi.yml
- filename: immuta-data-product-api-openapi.yml
  format: yaml
  label: Immuta Data Product API
  slug: immuta-data-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immuta/openapi/immuta-data-product-api-openapi.yml
- filename: immuta-data-source-api-openapi.yml
  format: yaml
  label: Immuta Data Source API
  slug: immuta-data-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immuta/openapi/immuta-data-source-api-openapi.yml
- filename: immuta-data-use-agreement-api-openapi.yml
  format: yaml
  label: Immuta Data Use Agreement API
  slug: immuta-data-use-agreement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immuta/openapi/immuta-data-use-agreement-api-openapi.yml
- filename: immuta-health-api-openapi.yml
  format: yaml
  label: Immuta Health API
  slug: immuta-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immuta/openapi/immuta-health-api-openapi.yml
- filename: immuta-metadata-api-openapi.yml
  format: yaml
  label: Immuta Metadata API
  slug: immuta-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immuta/openapi/immuta-metadata-api-openapi.yml
- filename: immuta-notification-api-openapi.yml
  format: yaml
  label: Immuta Notification API
  slug: immuta-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immuta/openapi/immuta-notification-api-openapi.yml
- filename: immuta-request-form-api-openapi.yml
  format: yaml
  label: Immuta Request Form API
  slug: immuta-request-form-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immuta/openapi/immuta-request-form-api-openapi.yml
- filename: immuta-settings-api-openapi.yml
  format: yaml
  label: Immuta Settings API
  slug: immuta-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immuta/openapi/immuta-settings-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: immuta.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb  5 20:52:37 2027 GMT
  host: www.immuta.com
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
- cert_expires: Feb  3 19:50:11 2027 GMT
  host: documentation.immuta.com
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
- host: your-immuta-url.immuta.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Immuta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Immuta, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Immuta
provider_slug: immuta
slug: immuta-domain-security
source_filename: immuta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.immuta.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 20:52:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: documentation.immuta.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:50:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: your-immuta-url.immuta.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: immuta.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/immuta/security/immuta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Governance
- Data Access Control
- Data Security
- Privacy
- Policy Management
- Data Marketplace
- Compliance
- Snowflake
- Databricks
- Analytics
- Agentic Data Access
---

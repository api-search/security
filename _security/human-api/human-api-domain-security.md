---
api_specs:
- filename: human-api-admin-api-openapi.yml
  format: yaml
  label: Human API Admin API
  slug: human-api-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/human-api/openapi/human-api-admin-api-openapi.yml
- filename: human-api-connect-api-openapi.yml
  format: yaml
  label: Human API Connect API
  slug: human-api-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/human-api/openapi/human-api-connect-api-openapi.yml
- filename: human-api-orders-api-openapi.yml
  format: yaml
  label: Human API Orders API
  slug: human-api-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/human-api/openapi/human-api-orders-api-openapi.yml
- filename: human-api-reports-api-openapi.yml
  format: yaml
  label: Human API Reports API
  slug: human-api-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/human-api/openapi/human-api-reports-api-openapi.yml
- filename: human-api-resources-api-openapi.yml
  format: yaml
  label: Human API Resources API
  slug: human-api-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/human-api/openapi/human-api-resources-api-openapi.yml
- filename: human-api-subscriptions-api-openapi.yml
  format: yaml
  label: Human API Subscriptions API
  slug: human-api-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/human-api/openapi/human-api-subscriptions-api-openapi.yml
- filename: human-api-users-api-openapi.yml
  format: yaml
  label: Human API Users API
  slug: human-api-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/human-api/openapi/human-api-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: humanapi.co
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Dec 26 20:36:25 2026 GMT
  host: humanapi.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 14:36:54 2027 GMT
  host: reference.humanapi.co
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
- cert_expires: May 20 23:59:59 2027 GMT
  host: api.humanapi.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Human API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Human API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Human API
provider_slug: human-api
slug: human-api-domain-security
source_filename: human-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: humanapi.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 20:36:25 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: reference.humanapi.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:36:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.humanapi.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: humanapi.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/human-api/security/human-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- United States
- Health Data
- Electronic Health Records
- Interoperability
- Remote Monitoring
- Wearables
- Life Insurance
- Clinical Data
- Health API
---

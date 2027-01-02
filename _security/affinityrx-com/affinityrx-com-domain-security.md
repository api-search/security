---
api_specs:
- filename: affinityrx-com-account-api-openapi.yml
  format: yaml
  label: AffinityRx Account API
  slug: affinityrx-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-account-api-openapi.yml
- filename: affinityrx-com-feedback-api-openapi.yml
  format: yaml
  label: AffinityRx Feedback API
  slug: affinityrx-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-feedback-api-openapi.yml
- filename: affinityrx-com-medications-api-openapi.yml
  format: yaml
  label: AffinityRx Medications API
  slug: affinityrx-com-medications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-medications-api-openapi.yml
- filename: affinityrx-com-orders-api-openapi.yml
  format: yaml
  label: AffinityRx Orders API
  slug: affinityrx-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-orders-api-openapi.yml
- filename: affinityrx-com-practices-api-openapi.yml
  format: yaml
  label: AffinityRx Practices API
  slug: affinityrx-com-practices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-practices-api-openapi.yml
- filename: affinityrx-com-webhooks-api-openapi.yml
  format: yaml
  label: AffinityRx Webhooks API
  slug: affinityrx-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-webhooks-api-openapi.yml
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
  domain: affinityrx.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 17:30:05 2027 GMT
  host: affinityrx.com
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
- cert_expires: Mar  4 22:12:32 2027 GMT
  host: docs.affinityrx.com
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
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: api.affinityrx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AffinityRx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AffinityRx, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AffinityRx
provider_slug: affinityrx-com
slug: affinityrx-com-domain-security
source_filename: affinityrx-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: affinityrx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 17:30:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.affinityrx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:12:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.affinityrx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: affinityrx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/affinityrx-com/security/affinityrx-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Pharmacy
- Health
- Compounding
- Telehealth
---

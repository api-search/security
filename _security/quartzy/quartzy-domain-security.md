---
api_specs:
- filename: quartzy-inventory-items-api-openapi.yml
  format: yaml
  label: Quartzy Inventory Items API
  slug: quartzy-inventory-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quartzy/openapi/quartzy-inventory-items-api-openapi.yml
- filename: quartzy-labs-api-openapi.yml
  format: yaml
  label: Quartzy Labs API
  slug: quartzy-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quartzy/openapi/quartzy-labs-api-openapi.yml
- filename: quartzy-order-requests-api-openapi.yml
  format: yaml
  label: Quartzy Order Requests API
  slug: quartzy-order-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quartzy/openapi/quartzy-order-requests-api-openapi.yml
- filename: quartzy-types-api-openapi.yml
  format: yaml
  label: Quartzy Types API
  slug: quartzy-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quartzy/openapi/quartzy-types-api-openapi.yml
- filename: quartzy-user-api-openapi.yml
  format: yaml
  label: Quartzy User API
  slug: quartzy-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quartzy/openapi/quartzy-user-api-openapi.yml
- filename: quartzy-webhooks-api-openapi.yml
  format: yaml
  label: Quartzy Webhooks API
  slug: quartzy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quartzy/openapi/quartzy-webhooks-api-openapi.yml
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
  domain: quartzy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Mar  8 10:51:34 2027 GMT
  host: www.quartzy.com
  hsts: true
  hsts_max_age: 3628800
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
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: docs.quartzy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: api.quartzy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Quartzy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quartzy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Quartzy
provider_slug: quartzy
slug: quartzy-domain-security
source_filename: quartzy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quartzy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:51:34 2027 GMT\n  hsts: true\n  hsts_max_age: 3628800\n- host: docs.quartzy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: false\n- host: api.quartzy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: quartzy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quartzy/security/quartzy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Lab Management
- Inventory
- Life Sciences
- Procurement
- Ordering
- Laboratory
- Webhook
---

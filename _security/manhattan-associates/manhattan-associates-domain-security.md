---
api_specs:
- filename: manhattan-associates-inbound-api-openapi.yml
  format: yaml
  label: manhattan-associates Inbound API
  slug: manhattan-associates-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhattan-associates/openapi/manhattan-associates-inbound-api-openapi.yml
- filename: manhattan-associates-inventory-api-openapi.yml
  format: yaml
  label: manhattan-associates Inventory API
  slug: manhattan-associates-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhattan-associates/openapi/manhattan-associates-inventory-api-openapi.yml
- filename: manhattan-associates-orders-api-openapi.yml
  format: yaml
  label: manhattan-associates Orders API
  slug: manhattan-associates-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhattan-associates/openapi/manhattan-associates-orders-api-openapi.yml
- filename: manhattan-associates-outbound-api-openapi.yml
  format: yaml
  label: manhattan-associates Outbound API
  slug: manhattan-associates-outbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhattan-associates/openapi/manhattan-associates-outbound-api-openapi.yml
- filename: manhattan-associates-promising-api-openapi.yml
  format: yaml
  label: manhattan-associates Promising API
  slug: manhattan-associates-promising-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhattan-associates/openapi/manhattan-associates-promising-api-openapi.yml
- filename: manhattan-associates-returns-api-openapi.yml
  format: yaml
  label: manhattan-associates Returns API
  slug: manhattan-associates-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhattan-associates/openapi/manhattan-associates-returns-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: manh.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Jan 22 00:55:14 2027 GMT
  host: developer.manh.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 10:39:54 2027 GMT
  host: www.manh.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 22 00:55:14 2027 GMT
  host: platform.developer.manh.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Manhattan Associates Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Manhattan Associates, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Manhattan Associates
provider_slug: manhattan-associates
slug: manhattan-associates-domain-security
source_filename: manhattan-associates-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.manh.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 00:55:14 2027 GMT\n  hsts: false\n- host: www.manh.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:39:54 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: platform.developer.manh.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 00:55:14 2027 GMT\n  hsts: null\ndomains:\n- domain: manh.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manhattan-associates/security/manhattan-associates-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Logistics
- Supply Chain
- Platform
- Software-as-a-Service
- Transportation
---

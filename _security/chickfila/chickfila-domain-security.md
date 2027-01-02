---
api_specs:
- filename: chickfila-accounts-api-openapi.yml
  format: yaml
  label: Chick-fil-A Accounts API
  slug: chickfila-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chickfila/openapi/chickfila-accounts-api-openapi.yml
- filename: chickfila-compliance-api-openapi.yml
  format: yaml
  label: Chick-fil-A Compliance API
  slug: chickfila-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chickfila/openapi/chickfila-compliance-api-openapi.yml
- filename: chickfila-compute-api-openapi.yml
  format: yaml
  label: Chick-fil-A Compute API
  slug: chickfila-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chickfila/openapi/chickfila-compute-api-openapi.yml
- filename: chickfila-databases-api-openapi.yml
  format: yaml
  label: Chick-fil-A Databases API
  slug: chickfila-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chickfila/openapi/chickfila-databases-api-openapi.yml
- filename: chickfila-identity-api-openapi.yml
  format: yaml
  label: Chick-fil-A Identity API
  slug: chickfila-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chickfila/openapi/chickfila-identity-api-openapi.yml
- filename: chickfila-networking-api-openapi.yml
  format: yaml
  label: Chick-fil-A Networking API
  slug: chickfila-networking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chickfila/openapi/chickfila-networking-api-openapi.yml
- filename: chickfila-storage-api-openapi.yml
  format: yaml
  label: Chick-fil-A Storage API
  slug: chickfila-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chickfila/openapi/chickfila-storage-api-openapi.yml
- filename: chickfila-summary-api-openapi.yml
  format: yaml
  label: Chick-fil-A Summary API
  slug: chickfila-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chickfila/openapi/chickfila-summary-api-openapi.yml
- filename: chickfila-system-api-openapi.yml
  format: yaml
  label: Chick-fil-A System API
  slug: chickfila-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chickfila/openapi/chickfila-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chick-fil-a.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Feb 21 21:44:42 2027 GMT
  host: www.chick-fil-a.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 12:01:13 2027 GMT
  host: order.chick-fil-a.com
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
name: Chick-fil-A Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chick-fil-A, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Chick-fil-A
provider_slug: chickfila
slug: chickfila-domain-security
source_filename: chickfila-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chick-fil-a.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:44:42 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: order.chick-fil-a.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:01:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: chick-fil-a.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chickfila/security/chickfila-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fast Food
- Restaurant
- Food and Beverage
- Loyalty
- Mobile Ordering
- Catering
---

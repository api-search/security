---
api_specs:
- filename: archer-daniels-midland-commodities-api-openapi.yml
  format: yaml
  label: Archer Daniels Midland Commodities API
  slug: archer-daniels-midland-commodities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archer-daniels-midland/openapi/archer-daniels-midland-commodities-api-openapi.yml
- filename: archer-daniels-midland-locations-api-openapi.yml
  format: yaml
  label: Archer Daniels Midland Locations API
  slug: archer-daniels-midland-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archer-daniels-midland/openapi/archer-daniels-midland-locations-api-openapi.yml
- filename: archer-daniels-midland-products-api-openapi.yml
  format: yaml
  label: Archer Daniels Midland Products API
  slug: archer-daniels-midland-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archer-daniels-midland/openapi/archer-daniels-midland-products-api-openapi.yml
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
  domain: adm.com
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
  - cisco
  - docusign
  - google
hosts:
- cert_expires: May 27 23:59:59 2027 GMT
  host: www.adm.com
  hsts: true
  hsts_max_age: 5184000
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
- host: api.adm.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Archer Daniels Midland Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Archer Daniels Midland, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Archer Daniels Midland
provider_slug: archer-daniels-midland
slug: archer-daniels-midland-domain-security
source_filename: archer-daniels-midland-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 5184000\n- host: api.adm.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: adm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/archer-daniels-midland/security/archer-daniels-midland-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agriculture
- Food Processing
- Commodities
- Supply Chain
- Fortune 100
- Nutrition
---

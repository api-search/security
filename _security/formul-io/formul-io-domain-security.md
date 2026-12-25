---
api_specs:
- filename: formul-io-calculators-api-openapi.yml
  format: yaml
  label: Formul.io Calculators API
  slug: formul-io-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-calculators-api-openapi.yml
- filename: formul-io-ingredients-api-openapi.yml
  format: yaml
  label: Formul.io Ingredients API
  slug: formul-io-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-ingredients-api-openapi.yml
- filename: formul-io-public-api-openapi.yml
  format: yaml
  label: Formul.io Public API
  slug: formul-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-public-api-openapi.yml
- filename: formul-io-recipes-api-openapi.yml
  format: yaml
  label: Formul.io Recipes API
  slug: formul-io-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-recipes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: formul.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 12:32:09 2027 GMT
  host: formul.io
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Formul.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Formul.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Formul.io
provider_slug: formul-io
slug: formul-io-domain-security
source_filename: formul-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: formul.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 12:32:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: formul.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/formul-io/security/formul-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Confectionery
- Food Science
- Recipe Formulation
- Water Activity
- Shelf Life
- MCP
- Food and Beverage
---

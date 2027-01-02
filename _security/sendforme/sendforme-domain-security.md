---
api_specs:
- filename: sendforme-account-api-openapi.yml
  format: yaml
  label: SendForMe Account API
  slug: sendforme-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-account-api-openapi.yml
- filename: sendforme-addresses-api-openapi.yml
  format: yaml
  label: SendForMe Addresses API
  slug: sendforme-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-addresses-api-openapi.yml
- filename: sendforme-guides-api-openapi.yml
  format: yaml
  label: SendForMe Guides API
  slug: sendforme-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-guides-api-openapi.yml
- filename: sendforme-letters-api-openapi.yml
  format: yaml
  label: SendForMe Letters API
  slug: sendforme-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-letters-api-openapi.yml
- filename: sendforme-pricing-api-openapi.yml
  format: yaml
  label: SendForMe Pricing API
  slug: sendforme-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-pricing-api-openapi.yml
- filename: sendforme-setups-api-openapi.yml
  format: yaml
  label: SendForMe Setups API
  slug: sendforme-setups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-setups-api-openapi.yml
- filename: sendforme-u-api-openapi.yml
  format: yaml
  label: SendForMe U API
  slug: sendforme-u-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-u-api-openapi.yml
- filename: sendforme-uploads-api-openapi.yml
  format: yaml
  label: SendForMe Uploads API
  slug: sendforme-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-uploads-api-openapi.yml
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
  domain: sendforme.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 26 03:26:37 2027 GMT
  host: sendforme.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SendForMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SendForMe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: SendForMe
provider_slug: sendforme
slug: sendforme-domain-security
source_filename: sendforme-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendforme.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 03:26:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sendforme.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendforme/security/sendforme-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Mail
- Automation
- Legal
---

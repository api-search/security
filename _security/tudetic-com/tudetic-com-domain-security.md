---
api_specs:
- filename: tudetic-com-compatibility-api-openapi.yml
  format: yaml
  label: Tudela Trading S.L. Compatibility API
  slug: tudetic-com-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tudetic-com/openapi/tudetic-com-compatibility-api-openapi.yml
- filename: tudetic-com-products-api-openapi.yml
  format: yaml
  label: Tudela Trading S.L. Products API
  slug: tudetic-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tudetic-com/openapi/tudetic-com-products-api-openapi.yml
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
  domain: tudetic.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 15:21:46 2027 GMT
  host: www.tudetic.com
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
name: Tudela Trading S.L. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tudela Trading S.L., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tudela Trading S.L.
provider_slug: tudetic-com
slug: tudetic-com-domain-security
source_filename: tudetic-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tudetic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 15:21:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tudetic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tudetic-com/security/tudetic-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Retail
- Spare Parts
- Spain
- Logistics
---

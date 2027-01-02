---
api_specs:
- filename: us-african-development-foundation-agency-api-openapi.yml
  format: yaml
  label: US African Development Foundation Agency API
  slug: us-african-development-foundation-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-african-development-foundation/openapi/us-african-development-foundation-agency-api-openapi.yml
- filename: us-african-development-foundation-awards-api-openapi.yml
  format: yaml
  label: US African Development Foundation Awards API
  slug: us-african-development-foundation-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-african-development-foundation/openapi/us-african-development-foundation-awards-api-openapi.yml
- filename: us-african-development-foundation-opportunities-api-openapi.yml
  format: yaml
  label: US African Development Foundation Opportunities API
  slug: us-african-development-foundation-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-african-development-foundation/openapi/us-african-development-foundation-opportunities-api-openapi.yml
- filename: us-african-development-foundation-recipients-api-openapi.yml
  format: yaml
  label: US African Development Foundation Recipients API
  slug: us-african-development-foundation-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-african-development-foundation/openapi/us-african-development-foundation-recipients-api-openapi.yml
- filename: us-african-development-foundation-spending-api-openapi.yml
  format: yaml
  label: US African Development Foundation Spending API
  slug: us-african-development-foundation-spending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-african-development-foundation/openapi/us-african-development-foundation-spending-api-openapi.yml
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
  domain: usadf.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usaspending.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 22:46:00 2027 GMT
  host: www.usadf.gov
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  1 03:46:59 2027 GMT
  host: www.usaspending.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 03:46:59 2027 GMT
  host: api.usaspending.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: US African Development Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US African Development Foundation, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: US African Development Foundation
provider_slug: us-african-development-foundation
slug: us-african-development-foundation-domain-security
source_filename: us-african-development-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usadf.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 22:46:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.usaspending.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:46:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.usaspending.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:46:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usadf.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: usaspending.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/us-african-development-foundation/security/us-african-development-foundation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- International Development
- Africa
- Grants
- Non-Profit
- Economic Development
---

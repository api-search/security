---
api_specs:
- filename: terna-fees-api-openapi.yml
  format: yaml
  label: Terna Fees API
  slug: terna-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terna/openapi/terna-fees-api-openapi.yml
- filename: terna-generation-api-openapi.yml
  format: yaml
  label: Terna Generation API
  slug: terna-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terna/openapi/terna-generation-api-openapi.yml
- filename: terna-ifees-api-openapi.yml
  format: yaml
  label: Terna Ifees API
  slug: terna-ifees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terna/openapi/terna-ifees-api-openapi.yml
- filename: terna-load-api-openapi.yml
  format: yaml
  label: Terna Load API
  slug: terna-load-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terna/openapi/terna-load-api-openapi.yml
- filename: terna-market-api-openapi.yml
  format: yaml
  label: Terna Market API
  slug: terna-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terna/openapi/terna-market-api-openapi.yml
- filename: terna-public-api-api-openapi.yml
  format: yaml
  label: Terna Public API
  slug: terna-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terna/openapi/terna-public-api-api-openapi.yml
- filename: terna-transparency-api-openapi.yml
  format: yaml
  label: Terna Transparency API
  slug: terna-transparency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terna/openapi/terna-transparency-api-openapi.yml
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
  domain: terna.it
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: www.terna.it
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: developer.terna.it
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 14 23:59:59 2027 GMT
  host: api.terna.it
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Terna Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Terna, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Terna
provider_slug: terna
slug: terna-domain-security
source_filename: terna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.terna.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: null\n- host: developer.terna.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: false\n- host: api.terna.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: terna.it\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/terna/security/terna-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Transmission
- Infrastructure
- Italy
- Renewables
---

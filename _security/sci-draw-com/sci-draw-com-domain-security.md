---
api_specs:
- filename: sci-draw-com-charts-api-openapi.yml
  format: yaml
  label: SciDraw AI Charts API
  slug: sci-draw-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sci-draw-com/openapi/sci-draw-com-charts-api-openapi.yml
- filename: sci-draw-com-credits-api-openapi.yml
  format: yaml
  label: SciDraw AI Credits API
  slug: sci-draw-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sci-draw-com/openapi/sci-draw-com-credits-api-openapi.yml
- filename: sci-draw-com-images-api-openapi.yml
  format: yaml
  label: SciDraw AI Images API
  slug: sci-draw-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sci-draw-com/openapi/sci-draw-com-images-api-openapi.yml
- filename: sci-draw-com-jobs-api-openapi.yml
  format: yaml
  label: SciDraw AI Jobs API
  slug: sci-draw-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sci-draw-com/openapi/sci-draw-com-jobs-api-openapi.yml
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
  domain: sci-draw.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 13:11:14 2027 GMT
  host: sci-draw.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SciDraw AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SciDraw AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SciDraw AI
provider_slug: sci-draw-com
slug: sci-draw-com-domain-security
source_filename: sci-draw-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sci-draw.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 13:11:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sci-draw.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sci-draw-com/security/sci-draw-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Scientific Illustration
- Data Visualization
- AI Tools
- Education
---

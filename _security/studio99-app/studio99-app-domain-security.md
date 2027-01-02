---
api_specs:
- filename: studio99-app-fonts-api-openapi.yml
  format: yaml
  label: Studio99 Fonts API
  slug: studio99-app-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-fonts-api-openapi.yml
- filename: studio99-app-generate-api-openapi.yml
  format: yaml
  label: Studio99 Generate API
  slug: studio99-app-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-generate-api-openapi.yml
- filename: studio99-app-library-api-openapi.yml
  format: yaml
  label: Studio99 Library API
  slug: studio99-app-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-library-api-openapi.yml
- filename: studio99-app-meta-api-openapi.yml
  format: yaml
  label: Studio99 Meta API
  slug: studio99-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-meta-api-openapi.yml
- filename: studio99-app-render-api-openapi.yml
  format: yaml
  label: Studio99 Render API
  slug: studio99-app-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-render-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: studio99.app
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 23:31:04 2027 GMT
  host: studio99.app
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
name: Studio99 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Studio99, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Studio99
provider_slug: studio99-app
slug: studio99-app-domain-security
source_filename: studio99-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: studio99.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:31:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: studio99.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/studio99-app/security/studio99-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Typography
- Calligraphy
- Design Editor
- Indian Scripts
- Templates
---

---
api_specs:
- filename: svglab-app-generate-api-openapi.yml
  format: yaml
  label: SVG Lab Generate API
  slug: svglab-app-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-generate-api-openapi.yml
- filename: svglab-app-guides-api-openapi.yml
  format: yaml
  label: SVG Lab Guides API
  slug: svglab-app-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-guides-api-openapi.yml
- filename: svglab-app-jobs-api-openapi.yml
  format: yaml
  label: SVG Lab Jobs API
  slug: svglab-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-jobs-api-openapi.yml
- filename: svglab-app-ops-api-openapi.yml
  format: yaml
  label: SVG Lab Ops API
  slug: svglab-app-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-ops-api-openapi.yml
- filename: svglab-app-projects-api-openapi.yml
  format: yaml
  label: SVG Lab Projects API
  slug: svglab-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-projects-api-openapi.yml
- filename: svglab-app-tools-api-openapi.yml
  format: yaml
  label: SVG Lab Tools API
  slug: svglab-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-tools-api-openapi.yml
- filename: svglab-app-uploads-api-openapi.yml
  format: yaml
  label: SVG Lab Uploads API
  slug: svglab-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-uploads-api-openapi.yml
- filename: svglab-app-usage-api-openapi.yml
  format: yaml
  label: SVG Lab Usage API
  slug: svglab-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svglab-app/openapi/svglab-app-usage-api-openapi.yml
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
  domain: svglab.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 23 16:31:03 2027 GMT
  host: svglab.app
  hsts: true
  hsts_max_age: 31536000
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
name: SVG Lab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SVG Lab, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SVG Lab
provider_slug: svglab-app
slug: svglab-app-domain-security
source_filename: svglab-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: svglab.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 16:31:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: svglab.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/svglab-app/security/svglab-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Design
- SVG
- Editor
- Free
---

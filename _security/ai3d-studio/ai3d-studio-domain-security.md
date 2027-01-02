---
api_specs:
- filename: ai3d-studio-batches-api-openapi.yml
  format: yaml
  label: AI3D Studio Batches API
  slug: ai3d-studio-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai3d-studio/openapi/ai3d-studio-batches-api-openapi.yml
- filename: ai3d-studio-capabilities-api-openapi.yml
  format: yaml
  label: AI3D Studio Capabilities API
  slug: ai3d-studio-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai3d-studio/openapi/ai3d-studio-capabilities-api-openapi.yml
- filename: ai3d-studio-generate-api-openapi.yml
  format: yaml
  label: AI3D Studio Generate API
  slug: ai3d-studio-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai3d-studio/openapi/ai3d-studio-generate-api-openapi.yml
- filename: ai3d-studio-health-api-openapi.yml
  format: yaml
  label: AI3D Studio Health API
  slug: ai3d-studio-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai3d-studio/openapi/ai3d-studio-health-api-openapi.yml
- filename: ai3d-studio-me-api-openapi.yml
  format: yaml
  label: AI3D Studio Me API
  slug: ai3d-studio-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai3d-studio/openapi/ai3d-studio-me-api-openapi.yml
- filename: ai3d-studio-quote-api-openapi.yml
  format: yaml
  label: AI3D Studio Quote API
  slug: ai3d-studio-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai3d-studio/openapi/ai3d-studio-quote-api-openapi.yml
- filename: ai3d-studio-tools-api-openapi.yml
  format: yaml
  label: AI3D Studio Tools API
  slug: ai3d-studio-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai3d-studio/openapi/ai3d-studio-tools-api-openapi.yml
- filename: ai3d-studio-workflows-api-openapi.yml
  format: yaml
  label: AI3D Studio Workflows API
  slug: ai3d-studio-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai3d-studio/openapi/ai3d-studio-workflows-api-openapi.yml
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
  domain: ai3d.studio
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 23 01:40:47 2027 GMT
  host: ai3d.studio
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AI3D Studio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI3D Studio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AI3D Studio
provider_slug: ai3d-studio
slug: ai3d-studio-domain-security
source_filename: ai3d-studio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ai3d.studio\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 01:40:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ai3d.studio\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai3d-studio/security/ai3d-studio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- 3D
- Generation
- Gaming
- 3D Printing
- Studio
---

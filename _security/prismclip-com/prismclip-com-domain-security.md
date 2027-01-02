---
api_specs:
- filename: prismclip-com-evidence-api-openapi.yml
  format: yaml
  label: PrismClip Evidence API
  slug: prismclip-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-evidence-api-openapi.yml
- filename: prismclip-com-jobs-api-openapi.yml
  format: yaml
  label: PrismClip Jobs API
  slug: prismclip-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-jobs-api-openapi.yml
- filename: prismclip-com-moments-api-openapi.yml
  format: yaml
  label: PrismClip Moments API
  slug: prismclip-com-moments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-moments-api-openapi.yml
- filename: prismclip-com-projects-api-openapi.yml
  format: yaml
  label: PrismClip Projects API
  slug: prismclip-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-projects-api-openapi.yml
- filename: prismclip-com-rendering-api-openapi.yml
  format: yaml
  label: PrismClip Rendering API
  slug: prismclip-com-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-rendering-api-openapi.yml
- filename: prismclip-com-sources-api-openapi.yml
  format: yaml
  label: PrismClip Sources API
  slug: prismclip-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-sources-api-openapi.yml
- filename: prismclip-com-submissions-api-openapi.yml
  format: yaml
  label: PrismClip Submissions API
  slug: prismclip-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-submissions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prismclip.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 10:28:55 2027 GMT
  host: prismclip.com
  hsts: false
  https: true
  https_record:
    alpn:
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
name: PrismClip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PrismClip, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PrismClip
provider_slug: prismclip-com
slug: prismclip-com-domain-security
source_filename: prismclip-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prismclip.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:28:55 2027 GMT\n  hsts: false\ndomains:\n- domain: prismclip.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prismclip-com/security/prismclip-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Video Editing
- AI Search
- Content Creation
- Software-as-a-Service
- Media
---

---
api_specs:
- filename: autorender-io-files-api-openapi.yml
  format: yaml
  label: Autorender Files API
  slug: autorender-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-files-api-openapi.yml
- filename: autorender-io-folders-api-openapi.yml
  format: yaml
  label: Autorender Folders API
  slug: autorender-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-folders-api-openapi.yml
- filename: autorender-io-sources-api-openapi.yml
  format: yaml
  label: Autorender Sources API
  slug: autorender-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-sources-api-openapi.yml
- filename: autorender-io-uploads-api-openapi.yml
  format: yaml
  label: Autorender Uploads API
  slug: autorender-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: autorender.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 26 09:42:21 2027 GMT
  host: autorender.io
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
name: Autorender Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autorender, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Autorender
provider_slug: autorender-io
slug: autorender-io-domain-security
source_filename: autorender-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autorender.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:42:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: autorender.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autorender-io/security/autorender-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Media
- Image
- Video
- CDN
- Image Transformation
- Digital Asset Management
- MCP
---

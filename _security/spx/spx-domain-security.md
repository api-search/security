---
api_specs:
- filename: spx-data-api-openapi.yml
  format: yaml
  label: SPX Graphics Data API
  slug: spx-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spx/openapi/spx-data-api-openapi.yml
- filename: spx-extensions-api-openapi.yml
  format: yaml
  label: SPX Graphics Extensions API
  slug: spx-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spx/openapi/spx-extensions-api-openapi.yml
- filename: spx-files-api-openapi.yml
  format: yaml
  label: SPX Graphics Files API
  slug: spx-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spx/openapi/spx-files-api-openapi.yml
- filename: spx-item-api-openapi.yml
  format: yaml
  label: SPX Graphics Item API
  slug: spx-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spx/openapi/spx-item-api-openapi.yml
- filename: spx-rundown-api-openapi.yml
  format: yaml
  label: SPX Graphics Rundown API
  slug: spx-rundown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spx/openapi/spx-rundown-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: spxgraphics.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 08:24:35 2027 GMT
  host: spxgraphics.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SPX Graphics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SPX Graphics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SPX Graphics
provider_slug: spx
slug: spx-domain-security
source_filename: spx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spxgraphics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 08:24:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: spxgraphics.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spx/security/spx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Broadcast
- Graphics
- Live Production
- Media
- Streaming
- Video Production
- Fortune 1000
---

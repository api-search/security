---
api_specs:
- filename: pipeworx-io-ask-api-openapi.yml
  format: yaml
  label: Pipeworx Ask API
  slug: pipeworx-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeworx-io/openapi/pipeworx-io-ask-api-openapi.yml
- filename: pipeworx-io-facts-api-openapi.yml
  format: yaml
  label: Pipeworx Facts API
  slug: pipeworx-io-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeworx-io/openapi/pipeworx-io-facts-api-openapi.yml
- filename: pipeworx-io-llms-txt-api-openapi.yml
  format: yaml
  label: Pipeworx Llms.txt API
  slug: pipeworx-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeworx-io/openapi/pipeworx-io-llms-txt-api-openapi.yml
- filename: pipeworx-io-tools-api-openapi.yml
  format: yaml
  label: Pipeworx Tools API
  slug: pipeworx-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeworx-io/openapi/pipeworx-io-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pipeworx.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 00:00:33 2027 GMT
  host: pipeworx.io
  hsts: true
  hsts_max_age: 15552000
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
name: Pipeworx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pipeworx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pipeworx
provider_slug: pipeworx-io
slug: pipeworx-io-domain-security
source_filename: pipeworx-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pipeworx.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:00:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: pipeworx.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pipeworx-io/security/pipeworx-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Artificial Intelligence
- Platform
- Real-Time
- Aggregation
---

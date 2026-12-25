---
api_specs:
- filename: mus-io-guide-api-openapi.yml
  format: yaml
  label: MUS.IO Guide API
  slug: mus-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-guide-api-openapi.yml
- filename: mus-io-instruments-api-openapi.yml
  format: yaml
  label: MUS.IO Instruments API
  slug: mus-io-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-instruments-api-openapi.yml
- filename: mus-io-jobs-api-openapi.yml
  format: yaml
  label: MUS.IO Jobs API
  slug: mus-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-jobs-api-openapi.yml
- filename: mus-io-oauth-api-openapi.yml
  format: yaml
  label: MUS.IO OAuth API
  slug: mus-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-oauth-api-openapi.yml
- filename: mus-io-status-api-openapi.yml
  format: yaml
  label: MUS.IO Status API
  slug: mus-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-status-api-openapi.yml
- filename: mus-io-usage-api-openapi.yml
  format: yaml
  label: MUS.IO Usage API
  slug: mus-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mus.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 19:08:24 2027 GMT
  host: mus.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MUS.IO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MUS.IO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: MUS.IO
provider_slug: mus-io
slug: mus-io-domain-security
source_filename: mus-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mus.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:08:24 2027 GMT\n  hsts: false\ndomains:\n- domain: mus.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mus-io/security/mus-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Music
- Audio
- Sampled Instruments
- Music Notation
- AI Agents
- MCP
- Rendering
---

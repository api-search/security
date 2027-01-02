---
api_specs:
- filename: osmaura-prospect-editions-api-openapi.yml
  format: yaml
  label: Osmaura Prospect Editions API
  slug: osmaura-prospect-editions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmaura/openapi/osmaura-prospect-editions-api-openapi.yml
- filename: osmaura-prospects-api-openapi.yml
  format: yaml
  label: Osmaura Prospects API
  slug: osmaura-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmaura/openapi/osmaura-prospects-api-openapi.yml
- filename: osmaura-signal-editions-api-openapi.yml
  format: yaml
  label: Osmaura Signal Editions API
  slug: osmaura-signal-editions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmaura/openapi/osmaura-signal-editions-api-openapi.yml
- filename: osmaura-signals-api-openapi.yml
  format: yaml
  label: Osmaura Signals API
  slug: osmaura-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmaura/openapi/osmaura-signals-api-openapi.yml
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
  domain: osmaura.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 19:53:07 2027 GMT
  host: osmaura.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 21:10:34 2027 GMT
  host: dashboard.osmaura.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Osmaura Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Osmaura, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Osmaura
provider_slug: osmaura
slug: osmaura-domain-security
source_filename: osmaura-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: osmaura.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:53:07 2027 GMT\n  hsts: false\n- host: dashboard.osmaura.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 21:10:34 2027 GMT\n  hsts: false\ndomains:\n- domain: osmaura.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/osmaura/security/osmaura-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Legal
- Legal Tech
- Artificial Intelligence
- Sales Enablement
- Business Development
- Y Combinator
- Market Intelligence
- Data
- Government Data
- Prospecting
---

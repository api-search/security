---
api_specs:
- filename: passportarchitect-com-countries-api-openapi.yml
  format: yaml
  label: Passport Architect Countries API
  slug: passportarchitect-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-countries-api-openapi.yml
- filename: passportarchitect-com-indicators-api-openapi.yml
  format: yaml
  label: Passport Architect Indicators API
  slug: passportarchitect-com-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-indicators-api-openapi.yml
- filename: passportarchitect-com-matrix-api-openapi.yml
  format: yaml
  label: Passport Architect Matrix API
  slug: passportarchitect-com-matrix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-matrix-api-openapi.yml
- filename: passportarchitect-com-programmes-api-openapi.yml
  format: yaml
  label: Passport Architect Programmes API
  slug: passportarchitect-com-programmes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-programmes-api-openapi.yml
- filename: passportarchitect-com-scores-api-openapi.yml
  format: yaml
  label: Passport Architect Scores API
  slug: passportarchitect-com-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-scores-api-openapi.yml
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
  domain: passportarchitect.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 26 20:34:15 2027 GMT
  host: www.passportarchitect.com
  hsts: false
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
name: Passport Architect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Passport Architect, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Passport Architect
provider_slug: passportarchitect-com
slug: passportarchitect-com-domain-security
source_filename: passportarchitect-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.passportarchitect.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 20:34:15 2027 GMT\n  hsts: false\ndomains:\n- domain: passportarchitect.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/passportarchitect-com/security/passportarchitect-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Relocation
- Citizenship
- Residency
- Immigration
- Tax
- Country Intelligence
- MCP
- Data API
- Mobility
---

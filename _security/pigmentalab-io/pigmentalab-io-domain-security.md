---
api_specs:
- filename: pigmentalab-io-dev-v1-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 API
  slug: pigmentalab-io-dev-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-api-openapi.yml
- filename: pigmentalab-io-dev-v1-extractor-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 Extractor API
  slug: pigmentalab-io-dev-v1-extractor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-extractor-api-openapi.yml
- filename: pigmentalab-io-dev-v1-mas-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 Mas API
  slug: pigmentalab-io-dev-v1-mas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-mas-api-openapi.yml
- filename: pigmentalab-io-dev-v1-trabajos-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 Trabajos API
  slug: pigmentalab-io-dev-v1-trabajos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-trabajos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pigmentalab.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 05:28:09 2027 GMT
  host: pigmentalab.io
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
name: PigmentaLab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PigmentaLab, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PigmentaLab
provider_slug: pigmentalab-io
slug: pigmentalab-io-domain-security
source_filename: pigmentalab-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pigmentalab.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 05:28:09 2027 GMT\n  hsts: false\ndomains:\n- domain: pigmentalab.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pigmentalab-io/security/pigmentalab-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- DTF Printing
- Textile Printing
- Image Processing
- Background Removal
- Image Upscaling
- Print on Demand
- MCP
- Artificial Intelligence
- Pre-Press
---

---
api_specs:
- filename: bitbank-applications-api-openapi.yml
  format: yaml
  label: bitbank Applications API
  slug: bitbank-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbank/openapi/bitbank-applications-api-openapi.yml
- filename: bitbank-bitbank-api-api-openapi.yml
  format: yaml
  label: bitbank Bitbank API
  slug: bitbank-bitbank-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbank/openapi/bitbank-bitbank-api-api-openapi.yml
- filename: bitbank-copilot-install-api-openapi.yml
  format: yaml
  label: bitbank Copilot Install API
  slug: bitbank-copilot-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbank/openapi/bitbank-copilot-install-api-openapi.yml
- filename: bitbank-octocat-api-openapi.yml
  format: yaml
  label: bitbank Octocat API
  slug: bitbank-octocat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbank/openapi/bitbank-octocat-api-openapi.yml
- filename: bitbank-organizations-api-openapi.yml
  format: yaml
  label: bitbank Organizations API
  slug: bitbank-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbank/openapi/bitbank-organizations-api-openapi.yml
- filename: bitbank-orgs-api-openapi.yml
  format: yaml
  label: bitbank Orgs API
  slug: bitbank-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbank/openapi/bitbank-orgs-api-openapi.yml
- filename: bitbank-path-api-openapi.yml
  format: yaml
  label: bitbank Path API
  slug: bitbank-path-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbank/openapi/bitbank-path-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bitbank.cc
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
- bimi: false
  caa:
  - 0 iodef "mailto:caarecordaware@microsoft.com"
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gh.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: bitbank.cc
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 13:20:31 2027 GMT
  host: gh.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: bitbank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for bitbank, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: bitbank
provider_slug: bitbank
slug: bitbank-domain-security
source_filename: bitbank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitbank.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gh.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 13:20:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bitbank.cc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gh.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:caarecordaware@microsoft.com\"\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf:\
  \ false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitbank/security/bitbank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Exchange
- Japan
- Finance
---

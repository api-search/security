---
api_specs:
- filename: thegtmdirectory-com-categories-api-openapi.yml
  format: yaml
  label: The GTM Directory Categories API
  slug: thegtmdirectory-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegtmdirectory-com/openapi/thegtmdirectory-com-categories-api-openapi.yml
- filename: thegtmdirectory-com-prices-api-openapi.yml
  format: yaml
  label: The GTM Directory Prices API
  slug: thegtmdirectory-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegtmdirectory-com/openapi/thegtmdirectory-com-prices-api-openapi.yml
- filename: thegtmdirectory-com-stats-api-openapi.yml
  format: yaml
  label: The GTM Directory Stats API
  slug: thegtmdirectory-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegtmdirectory-com/openapi/thegtmdirectory-com-stats-api-openapi.yml
- filename: thegtmdirectory-com-tools-api-openapi.yml
  format: yaml
  label: The GTM Directory Tools API
  slug: thegtmdirectory-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegtmdirectory-com/openapi/thegtmdirectory-com-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@jaymountconsulting.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: thegtmdirectory.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 06:00:09 2027 GMT
  host: thegtmdirectory.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The GTM Directory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The GTM Directory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: The GTM Directory
provider_slug: thegtmdirectory-com
slug: thegtmdirectory-com-domain-security
source_filename: thegtmdirectory-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thegtmdirectory.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:00:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thegtmdirectory.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:security@jaymountconsulting.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thegtmdirectory-com/security/thegtmdirectory-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Directory
- GTM-Tools
- Pricing Data
- MCP
- Sales Enablement
---

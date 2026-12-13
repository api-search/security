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
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@jaymountconsulting.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: thegtmdirectory.com
  spf: true
hosts:
- cert_expires: Jan 25 06:00:09 2027 GMT
  host: thegtmdirectory.com
  hsts: true
  hsts_max_age: 63072000
  https: true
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
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thegtmdirectory.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:00:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thegtmdirectory.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@jaymountconsulting.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thegtmdirectory-com/security/thegtmdirectory-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Directory
- GTM-Tools
- Pricing Data
- MCP
- Sales Enablement
---

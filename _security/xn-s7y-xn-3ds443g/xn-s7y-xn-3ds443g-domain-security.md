---
api_specs:
- filename: xn-s7y-xn-3ds443g-analytics-api-openapi.yml
  format: yaml
  label: 短.在线 Analytics API
  slug: xn-s7y-xn-3ds443g-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-analytics-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-campaign-packs-api-openapi.yml
  format: yaml
  label: 短.在线 Campaign packs API
  slug: xn-s7y-xn-3ds443g-campaign-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-campaign-packs-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-discovery-api-openapi.yml
  format: yaml
  label: 短.在线 Discovery API
  slug: xn-s7y-xn-3ds443g-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-discovery-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-links-api-openapi.yml
  format: yaml
  label: 短.在线 Links API
  slug: xn-s7y-xn-3ds443g-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-links-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-mcp-api-openapi.yml
  format: yaml
  label: 短.在线 MCP API
  slug: xn-s7y-xn-3ds443g-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-mcp-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-oauth-api-openapi.yml
  format: yaml
  label: 短.在线 OAuth API
  slug: xn-s7y-xn-3ds443g-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-oauth-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: true
  domain: xn--s7y.xn--3ds443g
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: 短.在线
  spf: false
hosts:
- cert_expires: Feb 10 23:27:11 2027 GMT
  host: xn--s7y.xn--3ds443g
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:27:11 2027 GMT
  host: 短.在线
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 短.在线 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 短.在线, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: 短.在线
provider_slug: xn-s7y-xn-3ds443g
slug: xn-s7y-xn-3ds443g-domain-security
source_filename: xn-s7y-xn-3ds443g-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xn--s7y.xn--3ds443g\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:27:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: 短.在线\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:27:11 2027 GMT\n  hsts: null\ndomains:\n- domain: xn--s7y.xn--3ds443g\n  dnssec: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n- domain: 短.在线\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/security/xn-s7y-xn-3ds443g-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Short Links
- QR Codes
- Finland
---

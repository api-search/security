---
api_specs:
- filename: webanto-com-catalog-api-openapi.yml
  format: yaml
  label: Webanto Catalog API
  slug: webanto-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-catalog-api-openapi.yml
- filename: webanto-com-connected-products-api-openapi.yml
  format: yaml
  label: Webanto Connected products API
  slug: webanto-com-connected-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-connected-products-api-openapi.yml
- filename: webanto-com-gateway-api-openapi.yml
  format: yaml
  label: Webanto Gateway API
  slug: webanto-com-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-gateway-api-openapi.yml
- filename: webanto-com-inference-api-openapi.yml
  format: yaml
  label: Webanto Inference API
  slug: webanto-com-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-inference-api-openapi.yml
- filename: webanto-com-jobs-api-openapi.yml
  format: yaml
  label: Webanto Jobs API
  slug: webanto-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-jobs-api-openapi.yml
- filename: webanto-com-mcp-api-openapi.yml
  format: yaml
  label: Webanto MCP API
  slug: webanto-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-mcp-api-openapi.yml
- filename: webanto-com-operations-api-openapi.yml
  format: yaml
  label: Webanto Operations API
  slug: webanto-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-operations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: webanto.com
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
- cert_expires: Jan 21 07:49:18 2027 GMT
  host: webanto.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 21 07:49:18 2027 GMT
  host: api.webanto.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Webanto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Webanto, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Webanto
provider_slug: webanto-com
slug: webanto-com-domain-security
source_filename: webanto-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webanto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:49:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.webanto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:49:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: webanto.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n \
  \ txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webanto-com/security/webanto-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- E-Commerce
- Content Generation
- Developer API
- Software-as-a-Service
---

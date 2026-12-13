---
api_specs:
- filename: singlefax-com-catalog-api-openapi.yml
  format: yaml
  label: SingleFax Catalog API
  slug: singlefax-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-catalog-api-openapi.yml
- filename: singlefax-com-commerce-api-openapi.yml
  format: yaml
  label: SingleFax Commerce API
  slug: singlefax-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-commerce-api-openapi.yml
- filename: singlefax-com-credits-api-openapi.yml
  format: yaml
  label: SingleFax Credits API
  slug: singlefax-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-credits-api-openapi.yml
- filename: singlefax-com-faxes-api-openapi.yml
  format: yaml
  label: SingleFax Faxes API
  slug: singlefax-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-faxes-api-openapi.yml
- filename: singlefax-com-inbox-api-openapi.yml
  format: yaml
  label: SingleFax Inbox API
  slug: singlefax-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-inbox-api-openapi.yml
- filename: singlefax-com-machine-api-openapi.yml
  format: yaml
  label: SingleFax Machine API
  slug: singlefax-com-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-machine-api-openapi.yml
- filename: singlefax-com-numbers-api-openapi.yml
  format: yaml
  label: SingleFax Numbers API
  slug: singlefax-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-numbers-api-openapi.yml
- filename: singlefax-com-uploads-api-openapi.yml
  format: yaml
  label: SingleFax Uploads API
  slug: singlefax-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-uploads-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "cloudflare.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-25'
    index:
    - alpn:
      - h2
      target: singlefax.com
    published: true
  dnssec: true
  domain: singlefax.com
  spf: true
hosts:
- cert_expires: Jan  3 19:31:10 2027 GMT
  host: singlefax.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SingleFax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SingleFax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SingleFax
provider_slug: singlefax-com
slug: singlefax-com-domain-security
source_filename: singlefax-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: singlefax.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 19:31:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: singlefax.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"cloudflare.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: true\n    index:\n    - target: singlefax.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/singlefax-com/security/singlefax-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fax
- Online Fax
- Communications
- Documents
- Payments
- MCP
- AI Agents
---

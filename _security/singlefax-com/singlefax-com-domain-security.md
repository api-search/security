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
- bimi: true
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "cloudflare.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: singlefax.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: singlefax.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  3 20:42:34 2027 GMT
  host: singlefax.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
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
name: SingleFax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SingleFax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SingleFax
provider_slug: singlefax-com
slug: singlefax-com-domain-security
source_filename: singlefax-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: singlefax.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 20:42:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: singlefax.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"cloudflare.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: singlefax.com\n   \
  \   alpn:\n      - h2\n    agents: []\n"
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

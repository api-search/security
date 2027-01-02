---
api_specs:
- filename: yardi-billing-and-payments-api-openapi.yml
  format: yaml
  label: Yardi Billing and Payments Interface
  slug: yardi-billing-and-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yardi/openapi/yardi-billing-and-payments-api-openapi.yml
- filename: yardi-common-data-api-openapi.yml
  format: yaml
  label: Yardi Common Data Interface
  slug: yardi-common-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yardi/openapi/yardi-common-data-api-openapi.yml
- filename: yardi-job-cost-api-openapi.yml
  format: yaml
  label: Yardi Job Cost Interface
  slug: yardi-job-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yardi/openapi/yardi-job-cost-api-openapi.yml
- filename: yardi-service-requests-api-openapi.yml
  format: yaml
  label: Yardi Service Requests Interface
  slug: yardi-service-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yardi/openapi/yardi-service-requests-api-openapi.yml
- filename: yardi-vendor-invoicing-api-openapi.yml
  format: yaml
  label: Yardi Vendor Invoicing Interface
  slug: yardi-vendor-invoicing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yardi/openapi/yardi-vendor-invoicing-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: yardi.com
  spf: true
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: claude.com
  spf: false
hosts:
- cert_expires: Feb  1 11:14:26 2027 GMT
  host: www.yardi.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 18 20:01:20 2027 GMT
  host: claude.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 19 12:55:13 2027 GMT
  host: mcp.virtuoso.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Yardi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yardi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Yardi
provider_slug: yardi
slug: yardi-domain-security
source_filename: yardi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.yardi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 11:14:26 2027 GMT\n  hsts: null\n- host: claude.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 20:01:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.virtuoso.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 12:55:13 2027 GMT\n  hsts: null\ndomains:\n- domain: yardi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n- domain: claude.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yardi/security/yardi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Commercial Real Estate
- Co-Working
- Investment Management
- MCP
- Multifamily
- Property Management
- PropTech
- Real Estate
- Residential
- Self Storage
- Senior Living
- Canada
- Rentals
- Affordable Housing
- Tenancy
- Payments
- Artificial Intelligence
---

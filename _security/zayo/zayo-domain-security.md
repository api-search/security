---
api_specs:
- filename: zayo-maintenance-cases-api-openapi.yml
  format: yaml
  label: Zayo Maintenance Cases API
  slug: zayo-maintenance-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zayo/openapi/zayo-maintenance-cases-api-openapi.yml
- filename: zayo-network-discovery-api-openapi.yml
  format: yaml
  label: Zayo Network Discovery API
  slug: zayo-network-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zayo/openapi/zayo-network-discovery-api-openapi.yml
- filename: zayo-order-api-openapi.yml
  format: yaml
  label: Zayo Order API
  slug: zayo-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zayo/openapi/zayo-order-api-openapi.yml
- filename: zayo-product-catalog-api-openapi.yml
  format: yaml
  label: Zayo Product Catalog API
  slug: zayo-product-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zayo/openapi/zayo-product-catalog-api-openapi.yml
- filename: zayo-quote-api-openapi.yml
  format: yaml
  label: Zayo Quote API
  slug: zayo-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zayo/openapi/zayo-quote-api-openapi.yml
- filename: zayo-service-inventory-api-openapi.yml
  format: yaml
  label: Zayo Service Inventory API
  slug: zayo-service-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zayo/openapi/zayo-service-inventory-api-openapi.yml
- filename: zayo-ticket-catalog-api-openapi.yml
  format: yaml
  label: Zayo Ticket Catalog API
  slug: zayo-ticket-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zayo/openapi/zayo-ticket-catalog-api-openapi.yml
- filename: zayo-ticketing-api-openapi.yml
  format: yaml
  label: Zayo Ticketing API
  slug: zayo-ticketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zayo/openapi/zayo-ticketing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zayo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 27 22:34:28 2027 GMT
  host: www.zayo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: developer.zayo.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: api.zayo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zayo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zayo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zayo
provider_slug: zayo
slug: zayo-domain-security
source_filename: zayo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zayo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:34:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.zayo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: false\n- host: api.zayo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zayo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild\
  \ \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zayo/security/zayo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Telecommunications
- Networking
- Connectivity
- Fiber
- Infrastructure
- Bandwidth
- Cloud Connectivity
- Ordering
- Ticketing
---

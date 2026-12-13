---
api_specs:
- filename: rithum-authentication-api-openapi.yml
  format: yaml
  label: Rithum Authentication API
  slug: rithum-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rithum/openapi/rithum-authentication-api-openapi.yml
- filename: rithum-catalog-api-openapi.yml
  format: yaml
  label: Rithum Catalog API
  slug: rithum-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rithum/openapi/rithum-catalog-api-openapi.yml
- filename: rithum-inventory-api-openapi.yml
  format: yaml
  label: Rithum Inventory API
  slug: rithum-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rithum/openapi/rithum-inventory-api-openapi.yml
- filename: rithum-invoices-api-openapi.yml
  format: yaml
  label: Rithum Invoices API
  slug: rithum-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rithum/openapi/rithum-invoices-api-openapi.yml
- filename: rithum-orders-api-openapi.yml
  format: yaml
  label: Rithum Orders API
  slug: rithum-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rithum/openapi/rithum-orders-api-openapi.yml
- filename: rithum-returns-api-openapi.yml
  format: yaml
  label: Rithum Returns API
  slug: rithum-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rithum/openapi/rithum-returns-api-openapi.yml
- filename: rithum-shipments-api-openapi.yml
  format: yaml
  label: Rithum Shipments API
  slug: rithum-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rithum/openapi/rithum-shipments-api-openapi.yml
- filename: rithum-streams-api-openapi.yml
  format: yaml
  label: Rithum Streams API
  slug: rithum-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rithum/openapi/rithum-streams-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: rithum.com
  spf: true
- caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "godaddy.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: dsco.io
  spf: true
hosts:
- cert_expires: Mar  9 23:31:08 2027 GMT
  host: www.rithum.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: api.dsco.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rithum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rithum, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rithum
provider_slug: rithum
slug: rithum-domain-security
source_filename: rithum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rithum.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:31:08 2027 GMT\n  hsts: false\n- host: api.dsco.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: rithum.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: dsco.io\n  dnssec: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"godaddy.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rithum/security/rithum-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Commerce
- Dropship
- Marketplace
- E-Commerce
- Supply Chain
- Retail
- B2B
- Platform
---

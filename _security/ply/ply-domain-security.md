---
api_specs:
- filename: ply-categories-api-openapi.yml
  format: yaml
  label: Ply Categories API
  slug: ply-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-categories-api-openapi.yml
- filename: ply-custom-fields-api-openapi.yml
  format: yaml
  label: Ply Custom Fields API
  slug: ply-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-custom-fields-api-openapi.yml
- filename: ply-equipment-api-openapi.yml
  format: yaml
  label: Ply Equipment API
  slug: ply-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-equipment-api-openapi.yml
- filename: ply-field-requests-api-openapi.yml
  format: yaml
  label: Ply Field Requests API
  slug: ply-field-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-field-requests-api-openapi.yml
- filename: ply-inventory-counts-api-openapi.yml
  format: yaml
  label: Ply Inventory Counts API
  slug: ply-inventory-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-inventory-counts-api-openapi.yml
- filename: ply-inventory-history-api-openapi.yml
  format: yaml
  label: Ply Inventory History API
  slug: ply-inventory-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-inventory-history-api-openapi.yml
- filename: ply-jobs-api-openapi.yml
  format: yaml
  label: Ply Jobs API
  slug: ply-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-jobs-api-openapi.yml
- filename: ply-kits-api-openapi.yml
  format: yaml
  label: Ply Kits API
  slug: ply-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-kits-api-openapi.yml
- filename: ply-locations-api-openapi.yml
  format: yaml
  label: Ply Locations API
  slug: ply-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-locations-api-openapi.yml
- filename: ply-materials-api-openapi.yml
  format: yaml
  label: Ply Materials API
  slug: ply-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-materials-api-openapi.yml
- filename: ply-pick-lists-api-openapi.yml
  format: yaml
  label: Ply Pick Lists API
  slug: ply-pick-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-pick-lists-api-openapi.yml
- filename: ply-purchase-orders-api-openapi.yml
  format: yaml
  label: Ply Purchase Orders API
  slug: ply-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-purchase-orders-api-openapi.yml
- filename: ply-reports-api-openapi.yml
  format: yaml
  label: Ply Reports API
  slug: ply-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-reports-api-openapi.yml
- filename: ply-returns-api-openapi.yml
  format: yaml
  label: Ply Returns API
  slug: ply-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-returns-api-openapi.yml
- filename: ply-rfqs-api-openapi.yml
  format: yaml
  label: Ply Rfqs API
  slug: ply-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-rfqs-api-openapi.yml
- filename: ply-suppliers-api-openapi.yml
  format: yaml
  label: Ply Suppliers API
  slug: ply-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-suppliers-api-openapi.yml
- filename: ply-tags-api-openapi.yml
  format: yaml
  label: Ply Tags API
  slug: ply-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-tags-api-openapi.yml
- filename: ply-users-api-openapi.yml
  format: yaml
  label: Ply Users API
  slug: ply-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ply/openapi/ply-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getply.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 21 13:54:22 2027 GMT
  host: www.getply.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ply Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ply, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ply
provider_slug: ply
slug: ply-domain-security
source_filename: ply-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getply.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 13:54:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getply.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ply/security/ply-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Inventory
- Procurement
- Purchase Orders
- Field Service Management
- Construction
- Trade
- Supply Chain
---

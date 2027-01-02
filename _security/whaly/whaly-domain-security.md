---
api_specs:
- filename: whaly-cdn-api-openapi.yml
  format: yaml
  label: Whaly CDN API
  slug: whaly-cdn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-cdn-api-openapi.yml
- filename: whaly-documents-api-openapi.yml
  format: yaml
  label: Whaly Documents API
  slug: whaly-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-documents-api-openapi.yml
- filename: whaly-exports-api-openapi.yml
  format: yaml
  label: Whaly Exports API
  slug: whaly-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-exports-api-openapi.yml
- filename: whaly-object-events-api-openapi.yml
  format: yaml
  label: Whaly Object Events API
  slug: whaly-object-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-object-events-api-openapi.yml
- filename: whaly-object-storage-api-openapi.yml
  format: yaml
  label: Whaly Object Storage API
  slug: whaly-object-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-object-storage-api-openapi.yml
- filename: whaly-objects-api-openapi.yml
  format: yaml
  label: Whaly Objects API
  slug: whaly-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-objects-api-openapi.yml
- filename: whaly-partner-portals-api-openapi.yml
  format: yaml
  label: Whaly Partner Portals API
  slug: whaly-partner-portals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-partner-portals-api-openapi.yml
- filename: whaly-roles-api-openapi.yml
  format: yaml
  label: Whaly Roles API
  slug: whaly-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-roles-api-openapi.yml
- filename: whaly-user-attributes-api-openapi.yml
  format: yaml
  label: Whaly User Attributes API
  slug: whaly-user-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-user-attributes-api-openapi.yml
- filename: whaly-warehouses-api-openapi.yml
  format: yaml
  label: Whaly Warehouses API
  slug: whaly-warehouses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-warehouses-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: whaly.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - notion
  - slack
  - stripe
hosts:
- cert_expires: Feb  8 23:23:48 2027 GMT
  host: whaly.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Whaly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whaly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Whaly
provider_slug: whaly
slug: whaly-domain-security
source_filename: whaly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whaly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:23:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: whaly.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - notion\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whaly/security/whaly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Analytics
- Business Intelligence
- Sales
- Revenue Intelligence
- Retail
- Data Warehouse
- Embedded Analytics
---

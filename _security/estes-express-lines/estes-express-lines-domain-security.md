---
api_specs:
- filename: estes-express-lines-api-key-api-openapi.yml
  format: yaml
  label: Estes Express Lines API Key API
  slug: estes-express-lines-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-api-key-api-openapi.yml
- filename: estes-express-lines-authentication-api-openapi.yml
  format: yaml
  label: Estes Express Lines Authentication API
  slug: estes-express-lines-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-authentication-api-openapi.yml
- filename: estes-express-lines-bol-api-openapi.yml
  format: yaml
  label: Estes Express Lines BOL API
  slug: estes-express-lines-bol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-bol-api-openapi.yml
- filename: estes-express-lines-images-api-openapi.yml
  format: yaml
  label: Estes Express Lines Images API
  slug: estes-express-lines-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-images-api-openapi.yml
- filename: estes-express-lines-invoice-api-openapi.yml
  format: yaml
  label: Estes Express Lines Invoice API
  slug: estes-express-lines-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-invoice-api-openapi.yml
- filename: estes-express-lines-pickup-api-openapi.yml
  format: yaml
  label: Estes Express Lines Pickup API
  slug: estes-express-lines-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-pickup-api-openapi.yml
- filename: estes-express-lines-pickup-subscription-api-openapi.yml
  format: yaml
  label: Estes Express Lines Pickup Subscription API
  slug: estes-express-lines-pickup-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-pickup-subscription-api-openapi.yml
- filename: estes-express-lines-rate-quote-api-openapi.yml
  format: yaml
  label: Estes Express Lines Rate Quote API
  slug: estes-express-lines-rate-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-rate-quote-api-openapi.yml
- filename: estes-express-lines-routeguides-api-openapi.yml
  format: yaml
  label: Estes Express Lines Route Guides API
  slug: estes-express-lines-routeguides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-routeguides-api-openapi.yml
- filename: estes-express-lines-shipment-subscription-api-openapi.yml
  format: yaml
  label: Estes Express Lines Shipment Subscription API
  slug: estes-express-lines-shipment-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-shipment-subscription-api-openapi.yml
- filename: estes-express-lines-shipment-tracking-api-openapi.yml
  format: yaml
  label: Estes Express Lines Shipment Tracking API
  slug: estes-express-lines-shipment-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-shipment-tracking-api-openapi.yml
- filename: estes-express-lines-shipments-api-openapi.yml
  format: yaml
  label: Estes Express Lines Shipments API
  slug: estes-express-lines-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-shipments-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "godaddy.com"
  - 0 issuewild "globalsign.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: estes-express.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: cloudapi.estes-express.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Estes Express Lines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Estes Express Lines, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Estes Express Lines
provider_slug: estes-express-lines
slug: estes-express-lines-domain-security
source_filename: estes-express-lines-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloudapi.estes-express.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: estes-express.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/estes-express-lines/security/estes-express-lines-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Freight
- Logistics
- Shipping
- LTL
---

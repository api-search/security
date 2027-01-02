---
api_specs:
- filename: postnl-shipment-api-openapi.yml
  format: yaml
  label: PostNL Shipment API v4
  slug: shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-shipment-api-openapi.yml
- filename: postnl-barcode-api-openapi.yml
  format: yaml
  label: PostNL Barcode API
  slug: barcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-barcode-api-openapi.yml
- filename: postnl-confirming-api-openapi.yml
  format: yaml
  label: PostNL Confirming API
  slug: confirming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-confirming-api-openapi.yml
- filename: postnl-labelling-api-openapi.yml
  format: yaml
  label: PostNL Labelling API
  slug: labelling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-labelling-api-openapi.yml
- filename: postnl-shippingstatus-api-openapi.yml
  format: yaml
  label: PostNL Shipping Status API
  slug: shippingstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-shippingstatus-api-openapi.yml
- filename: postnl-checkout-api-openapi.yml
  format: yaml
  label: PostNL Checkout API
  slug: checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-checkout-api-openapi.yml
- filename: postnl-postalcode-check-api-openapi.yml
  format: yaml
  label: PostNL Checkout Postalcode Check API
  slug: postalcode-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-postalcode-check-api-openapi.yml
- filename: postnl-deliverydate-api-openapi.yml
  format: yaml
  label: PostNL Deliverydate API
  slug: deliverydate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-deliverydate-api-openapi.yml
- filename: postnl-locations-api-openapi.yml
  format: yaml
  label: PostNL Locations API
  slug: locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-locations-api-openapi.yml
- filename: postnl-timeframes-api-openapi.yml
  format: yaml
  label: PostNL Timeframes API
  slug: timeframes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-timeframes-api-openapi.yml
- filename: postnl-consigments-api-openapi.yml
  format: yaml
  label: PostNL Consigments API
  slug: postnl-consigments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-consigments-api-openapi.yml
- filename: postnl-address-api-openapi.yml
  format: yaml
  label: PostNL Address API
  slug: postnl-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnl/openapi/postnl-address-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: postnl.nl
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - postman
hosts:
- cert_expires: Mar 14 11:53:15 2027 GMT
  host: www.postnl.nl
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 11:53:15 2027 GMT
  host: developer.postnl.nl
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 11:53:15 2027 GMT
  host: api.postnl.nl
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PostNL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostNL, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PostNL
provider_slug: postnl
slug: postnl-domain-security
source_filename: postnl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.postnl.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:53:15 2027 GMT\n  hsts: null\n- host: developer.postnl.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:53:15 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.postnl.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:53:15 2027 GMT\n  hsts: null\ndomains:\n- domain: postnl.nl\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postnl/security/postnl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Shipping
- Logistics
- Postal
- Netherlands
- Parcel
- Address Validation
- E-Commerce
---

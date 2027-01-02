---
api_specs:
- filename: drycleancloud-business-and-reporting-api-openapi.yml
  format: yaml
  label: CleanCloud Business and Reporting API
  slug: drycleancloud-business-and-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drycleancloud/openapi/drycleancloud-business-and-reporting-api-openapi.yml
- filename: drycleancloud-customers-api-openapi.yml
  format: yaml
  label: CleanCloud Customers API
  slug: drycleancloud-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drycleancloud/openapi/drycleancloud-customers-api-openapi.yml
- filename: drycleancloud-messaging-api-openapi.yml
  format: yaml
  label: CleanCloud Messaging API
  slug: drycleancloud-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drycleancloud/openapi/drycleancloud-messaging-api-openapi.yml
- filename: drycleancloud-orders-api-openapi.yml
  format: yaml
  label: CleanCloud Orders API
  slug: drycleancloud-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drycleancloud/openapi/drycleancloud-orders-api-openapi.yml
- filename: drycleancloud-payments-api-openapi.yml
  format: yaml
  label: CleanCloud Payments API
  slug: drycleancloud-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drycleancloud/openapi/drycleancloud-payments-api-openapi.yml
- filename: drycleancloud-pickup-and-delivery-api-openapi.yml
  format: yaml
  label: CleanCloud Pickup and Delivery API
  slug: drycleancloud-pickup-and-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drycleancloud/openapi/drycleancloud-pickup-and-delivery-api-openapi.yml
- filename: drycleancloud-products-api-openapi.yml
  format: yaml
  label: CleanCloud Products API
  slug: drycleancloud-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drycleancloud/openapi/drycleancloud-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cleancloudapp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: May 31 00:23:02 2027 GMT
  host: cleancloudapp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CleanCloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CleanCloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CleanCloud
provider_slug: drycleancloud
slug: drycleancloud-domain-security
source_filename: drycleancloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cleancloudapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 31 00:23:02 2027 GMT\n  hsts: false\ndomains:\n- domain: cleancloudapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/drycleancloud/security/drycleancloud-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Dry Cleaning
- Laundry
- Point-of-Sale
- Field Service Management
- Pickup and Delivery
- Small Business
---

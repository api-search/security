---
api_specs:
- filename: parcelsapp-webhooks-api-openapi.yml
  format: yaml
  label: Parcels App Webhooks API
  slug: parcelsapp-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-webhooks-api-openapi.yml
- filename: parcelsapp-account-api-openapi.yml
  format: yaml
  label: Parcels App Account API
  slug: parcelsapp-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-account-api-openapi.yml
- filename: parcelsapp-delivery-estimates-api-openapi.yml
  format: yaml
  label: Parcels App Delivery Estimates API
  slug: parcelsapp-delivery-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-delivery-estimates-api-openapi.yml
- filename: parcelsapp-tracking-api-openapi.yml
  format: yaml
  label: Parcels App Tracking API
  slug: parcelsapp-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-tracking-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: parcelsapp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 14:19:13 2027 GMT
  host: parcelsapp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Parcels App Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parcels App, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Parcels App
provider_slug: parcelsapp
slug: parcelsapp-domain-security
source_filename: parcelsapp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parcelsapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 13 14:19:13 2027 GMT\n  hsts: false\ndomains:\n- domain: parcelsapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parcelsapp/security/parcelsapp-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Parcel Tracking
- Shipment Status
- Package Tracking
- Logistics
- Shipping
- Carrier
---

---
api_specs:
- filename: tradlinxinc-embedded-mapview-api-openapi.yml
  format: yaml
  label: Tradlinx Embedded MapView API
  slug: tradlinxinc-embedded-mapview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-embedded-mapview-api-openapi.yml
- filename: tradlinxinc-port-congestion-api-api-openapi.yml
  format: yaml
  label: Tradlinx Port Congestion API
  slug: tradlinxinc-port-congestion-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-port-congestion-api-api-openapi.yml
- filename: tradlinxinc-references-api-openapi.yml
  format: yaml
  label: Tradlinx References API
  slug: tradlinxinc-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-references-api-openapi.yml
- filename: tradlinxinc-shipment-tracking-apis-api-openapi.yml
  format: yaml
  label: Tradlinx Shipment Tracking APIs API
  slug: tradlinxinc-shipment-tracking-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-shipment-tracking-apis-api-openapi.yml
- filename: tradlinxinc-supply-chain-issue-monitoring-api-api-openapi.yml
  format: yaml
  label: Tradlinx Supply Chain Issue Monitoring API
  slug: tradlinxinc-supply-chain-issue-monitoring-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-supply-chain-issue-monitoring-api-api-openapi.yml
- filename: tradlinxinc-vessel-tracking-api-api-openapi.yml
  format: yaml
  label: Tradlinx Vessel Tracking API
  slug: tradlinxinc-vessel-tracking-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-vessel-tracking-api-api-openapi.yml
- filename: tradlinxinc-webhook-api-openapi.yml
  format: yaml
  label: Tradlinx Webhook API
  slug: tradlinxinc-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tradlinx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jun 15 23:59:59 2027 GMT
  host: www.tradlinx.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tradlinx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tradlinx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tradlinx
provider_slug: tradlinxinc
slug: tradlinxinc-domain-security
source_filename: tradlinxinc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tradlinx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: tradlinx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradlinxinc/security/tradlinxinc-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Logistics
- Supply Chain
- Shipment Tracking
- Container Tracking
- Vessel Tracking
- Ocean Freight
- Port Congestion
---

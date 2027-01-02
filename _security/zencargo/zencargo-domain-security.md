---
api_specs:
- filename: zencargo-openapi-generated.yml
  format: yaml
  label: Zencargo API
  slug: zencargo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zencargo/openapi/_ae-authored/zencargo-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: zencargo.com
  spf: true
hosts:
- cert_expires: Jan 12 13:26:01 2027 GMT
  host: www.zencargo.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 12 17:28:13 2027 GMT
  host: api-docs.zencargo.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: zawesomedev.api.staging.zencargo.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zencargo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zencargo, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zencargo
provider_slug: zencargo
slug: zencargo-domain-security
source_filename: zencargo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zencargo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 13:26:01 2027 GMT\n  hsts: false\n- host: api-docs.zencargo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 17:28:13 2027 GMT\n  hsts: false\n- host: zawesomedev.api.staging.zencargo.com\n  https: false\ndomains:\n- domain: zencargo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zencargo/security/zencargo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Freight Forwarding
- Supply Chain
- Logistics
- Ocean Freight
- Shipment Tracking
- Booking
- Supply Chain Visibility
- Freight
- Software-as-a-Service
- GraphQL
---

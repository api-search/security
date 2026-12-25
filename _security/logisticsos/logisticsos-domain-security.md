---
api_specs:
- filename: logisticsos-clustering-apis-api-openapi.yml
  format: yaml
  label: LogisticsOS Clustering APIs API
  slug: logisticsos-clustering-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-clustering-apis-api-openapi.yml
- filename: logisticsos-optimization-apis-api-openapi.yml
  format: yaml
  label: LogisticsOS Optimization APIs API
  slug: logisticsos-optimization-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-optimization-apis-api-openapi.yml
- filename: logisticsos-route-optimization-api-openapi.yml
  format: yaml
  label: LogisticsOS route optimization API
  slug: logisticsos-route-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-route-optimization-api-openapi.yml
- filename: logisticsos-routing-apis-api-openapi.yml
  format: yaml
  label: LogisticsOS Routing APIs API
  slug: logisticsos-routing-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-routing-apis-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: logisticsos.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 17 11:23:07 2027 GMT
  host: logisticsos.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LogisticsOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LogisticsOS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: LogisticsOS
provider_slug: logisticsos
slug: logisticsos-domain-security
source_filename: logisticsos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: logisticsos.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 11:23:07 2027 GMT\n  hsts: false\ndomains:\n- domain: logisticsos.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/logisticsos/security/logisticsos-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Route Optimization
- Logistics
- Last-Mile Delivery
- Fleet Management
- Delivery Planning
- Vehicle Routing
---

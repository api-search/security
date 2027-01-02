---
api_specs:
- filename: landgate-datasets-api-openapi.yml
  format: yaml
  label: Landgate Datasets API
  slug: landgate-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landgate/openapi/landgate-datasets-api-openapi.yml
- filename: landgate-discovery-api-openapi.yml
  format: yaml
  label: Landgate Discovery API
  slug: landgate-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landgate/openapi/landgate-discovery-api-openapi.yml
- filename: landgate-organizations-api-openapi.yml
  format: yaml
  label: Landgate Organizations API
  slug: landgate-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landgate/openapi/landgate-organizations-api-openapi.yml
- filename: landgate-query-api-openapi.yml
  format: yaml
  label: Landgate Query API
  slug: landgate-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landgate/openapi/landgate-query-api-openapi.yml
- filename: landgate-server-api-openapi.yml
  format: yaml
  label: Landgate Server API
  slug: landgate-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landgate/openapi/landgate-server-api-openapi.yml
- filename: landgate-services-api-openapi.yml
  format: yaml
  label: Landgate Services API
  slug: landgate-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landgate/openapi/landgate-services-api-openapi.yml
- filename: landgate-site-api-openapi.yml
  format: yaml
  label: Landgate Site API
  slug: landgate-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landgate/openapi/landgate-site-api-openapi.yml
- filename: landgate-wfs-api-openapi.yml
  format: yaml
  label: Landgate WFS API
  slug: landgate-wfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landgate/openapi/landgate-wfs-api-openapi.yml
- filename: landgate-wms-api-openapi.yml
  format: yaml
  label: Landgate WMS API
  slug: landgate-wms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landgate/openapi/landgate-wms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: wa.gov.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 31 10:23:05 2027 GMT
  host: www.landgate.wa.gov.au
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: www.data.wa.gov.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  9 00:06:10 2027 GMT
  host: land-enquiry.app.landgate.wa.gov.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Landgate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Landgate, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Landgate
provider_slug: landgate
slug: landgate-domain-security
source_filename: landgate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.landgate.wa.gov.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 10:23:05 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.data.wa.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: land-enquiry.app.landgate.wa.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 00:06:10 2027 GMT\n  hsts: null\ndomains:\n- domain: wa.gov.au\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/landgate/security/landgate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Real Estate
- Australia
- Land Registry
- Title
- Valuation
- Property Data
- Open Data
- Geospatial
- Government
- Conveyancing
- PropTech
---

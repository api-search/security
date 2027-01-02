---
api_specs:
- filename: land-insight-additional-opportunities-api-openapi.yml
  format: yaml
  label: Land Insight Additional Opportunities API
  slug: land-insight-additional-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-additional-opportunities-api-openapi.yml
- filename: land-insight-development-constraints-api-openapi.yml
  format: yaml
  label: Land Insight Development Constraints API
  slug: land-insight-development-constraints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-development-constraints-api-openapi.yml
- filename: land-insight-development-opportunities-api-openapi.yml
  format: yaml
  label: Land Insight Development Opportunities API
  slug: land-insight-development-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-development-opportunities-api-openapi.yml
- filename: land-insight-getting-started-api-openapi.yml
  format: yaml
  label: Land Insight Getting Started API
  slug: land-insight-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-getting-started-api-openapi.yml
- filename: land-insight-land-availability-assessment-api-openapi.yml
  format: yaml
  label: Land Insight Land Availability Assessment API
  slug: land-insight-land-availability-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-land-availability-assessment-api-openapi.yml
- filename: land-insight-local-policy-api-openapi.yml
  format: yaml
  label: Land Insight Local Policy API
  slug: land-insight-local-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-local-policy-api-openapi.yml
- filename: land-insight-ownership-api-openapi.yml
  format: yaml
  label: Land Insight Ownership API
  slug: land-insight-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-ownership-api-openapi.yml
- filename: land-insight-parcels-api-openapi.yml
  format: yaml
  label: Land Insight Parcels API
  slug: land-insight-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-parcels-api-openapi.yml
- filename: land-insight-planning-applications-api-openapi.yml
  format: yaml
  label: Land Insight Planning Applications API
  slug: land-insight-planning-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-planning-applications-api-openapi.yml
- filename: land-insight-power-api-openapi.yml
  format: yaml
  label: Land Insight Power API
  slug: land-insight-power-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-power-api-openapi.yml
- filename: land-insight-renewable-energy-planning-db-api-openapi.yml
  format: yaml
  label: Land Insight Renewable Energy Planning DB API
  slug: land-insight-renewable-energy-planning-db-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-renewable-energy-planning-db-api-openapi.yml
- filename: land-insight-strategic-industrial-location-api-openapi.yml
  format: yaml
  label: Land Insight Strategic Industrial Location API
  slug: land-insight-strategic-industrial-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/land-insight/openapi/land-insight-strategic-industrial-location-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: land.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  1 00:13:04 2027 GMT
  host: land.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 23:59:59 2027 GMT
  host: app.land.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Land Insight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Land Insight, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Land Insight
provider_slug: land-insight
slug: land-insight-domain-security
source_filename: land-insight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: land.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:13:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.land.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: land.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/land-insight/security/land-insight-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Real Estate
- Property
- Land
- Planning
- Geospatial
- Data
- United Kingdom
- PropTech
- Construction
---

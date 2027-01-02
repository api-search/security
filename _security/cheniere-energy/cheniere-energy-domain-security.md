---
api_specs:
- filename: cheniere-energy-capacity-api-openapi.yml
  format: yaml
  label: Cheniere Energy Capacity API
  slug: cheniere-energy-capacity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheniere-energy/openapi/cheniere-energy-capacity-api-openapi.yml
- filename: cheniere-energy-discovery-api-openapi.yml
  format: yaml
  label: Cheniere Energy Discovery API
  slug: cheniere-energy-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheniere-energy/openapi/cheniere-energy-discovery-api-openapi.yml
- filename: cheniere-energy-documents-api-openapi.yml
  format: yaml
  label: Cheniere Energy Documents API
  slug: cheniere-energy-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheniere-energy/openapi/cheniere-energy-documents-api-openapi.yml
- filename: cheniere-energy-gas-quality-api-openapi.yml
  format: yaml
  label: Cheniere Energy Gas Quality API
  slug: cheniere-energy-gas-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheniere-energy/openapi/cheniere-energy-gas-quality-api-openapi.yml
- filename: cheniere-energy-imbalances-api-openapi.yml
  format: yaml
  label: Cheniere Energy Imbalances API
  slug: cheniere-energy-imbalances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheniere-energy/openapi/cheniere-energy-imbalances-api-openapi.yml
- filename: cheniere-energy-index-of-customers-api-openapi.yml
  format: yaml
  label: Cheniere Energy Index of Customers API
  slug: cheniere-energy-index-of-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheniere-energy/openapi/cheniere-energy-index-of-customers-api-openapi.yml
- filename: cheniere-energy-notices-api-openapi.yml
  format: yaml
  label: Cheniere Energy Notices API
  slug: cheniere-energy-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheniere-energy/openapi/cheniere-energy-notices-api-openapi.yml
- filename: cheniere-energy-reference-data-api-openapi.yml
  format: yaml
  label: Cheniere Energy Reference Data API
  slug: cheniere-energy-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheniere-energy/openapi/cheniere-energy-reference-data-api-openapi.yml
- filename: cheniere-energy-telemetry-api-openapi.yml
  format: yaml
  label: Cheniere Energy Telemetry API
  slug: cheniere-energy-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheniere-energy/openapi/cheniere-energy-telemetry-api-openapi.yml
- filename: cheniere-energy-transactional-reporting-api-openapi.yml
  format: yaml
  label: Cheniere Energy Transactional Reporting API
  slug: cheniere-energy-transactional-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheniere-energy/openapi/cheniere-energy-transactional-reporting-api-openapi.yml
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
  domain: cheniere.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - docusign
  - microsoft
hosts:
- cert_expires: Mar 15 09:05:27 2027 GMT
  host: www.cheniere.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: lngconnectionapi.cheniere.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cheniere Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cheniere Energy, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cheniere Energy
provider_slug: cheniere-energy
slug: cheniere-energy-domain-security
source_filename: cheniere-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cheniere.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 09:05:27 2027 GMT\n  hsts: null\n- host: lngconnectionapi.cheniere.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cheniere.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - docusign\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cheniere-energy/security/cheniere-energy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Corpus Christi
- Energy
- Export
- FERC
- Houston
- Informational Postings
- LNG
- Liquefaction
- NAESB
- Natural Gas
- Open Data
- Pipelines
- Regasification
- Sabine Pass
- Texas
---

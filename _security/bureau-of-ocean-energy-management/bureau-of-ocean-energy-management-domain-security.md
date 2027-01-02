---
api_specs:
- filename: bureau-of-ocean-energy-management-catalog-api-openapi.yml
  format: yaml
  label: Bureau of Ocean Energy Management Catalog API
  slug: bureau-of-ocean-energy-management-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-ocean-energy-management/openapi/bureau-of-ocean-energy-management-catalog-api-openapi.yml
- filename: bureau-of-ocean-energy-management-collection-api-openapi.yml
  format: yaml
  label: Bureau of Ocean Energy Management Collection API
  slug: bureau-of-ocean-energy-management-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-ocean-energy-management/openapi/bureau-of-ocean-energy-management-collection-api-openapi.yml
- filename: bureau-of-ocean-energy-management-geoservice-beta-api-openapi.yml
  format: yaml
  label: Bureau of Ocean Energy Management Geoservice Beta API
  slug: bureau-of-ocean-energy-management-geoservice-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-ocean-energy-management/openapi/bureau-of-ocean-energy-management-geoservice-beta-api-openapi.yml
- filename: bureau-of-ocean-energy-management-ogcitem-api-openapi.yml
  format: yaml
  label: Bureau of Ocean Energy Management Ogc Item API
  slug: bureau-of-ocean-energy-management-ogcitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-ocean-energy-management/openapi/bureau-of-ocean-energy-management-ogcitem-api-openapi.yml
- filename: bureau-of-ocean-energy-management-ogcitemaggregation-api-openapi.yml
  format: yaml
  label: Bureau of Ocean Energy Management Ogc Item Aggregation API
  slug: bureau-of-ocean-energy-management-ogcitemaggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-ocean-energy-management/openapi/bureau-of-ocean-energy-management-ogcitemaggregation-api-openapi.yml
- filename: bureau-of-ocean-energy-management-ogcroot-api-openapi.yml
  format: yaml
  label: Bureau of Ocean Energy Management Ogc Root API
  slug: bureau-of-ocean-energy-management-ogcroot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-ocean-energy-management/openapi/bureau-of-ocean-energy-management-ogcroot-api-openapi.yml
- filename: bureau-of-ocean-energy-management-ogcrootconformance-api-openapi.yml
  format: yaml
  label: Bureau of Ocean Energy Management Ogc Root Conformance API
  slug: bureau-of-ocean-energy-management-ogcrootconformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-ocean-energy-management/openapi/bureau-of-ocean-energy-management-ogcrootconformance-api-openapi.yml
- filename: bureau-of-ocean-energy-management-queryable-api-openapi.yml
  format: yaml
  label: Bureau of Ocean Energy Management Queryable API
  slug: bureau-of-ocean-energy-management-queryable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-ocean-energy-management/openapi/bureau-of-ocean-energy-management-queryable-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: boem.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
  - openai
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: marinecadastre.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.boem.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 07:55:41 2027 GMT
  host: marinecadastre.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: gis.boem.gov
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bureau of Ocean Energy Management Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bureau of Ocean Energy Management, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bureau of Ocean Energy Management
provider_slug: bureau-of-ocean-energy-management
slug: bureau-of-ocean-energy-management-domain-security
source_filename: bureau-of-ocean-energy-management-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.boem.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: marinecadastre.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:55:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gis.boem.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: boem.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  - openai\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: marinecadastre.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bureau-of-ocean-energy-management/security/bureau-of-ocean-energy-management-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Energy
- Federal Government
- Marine
- Ocean
- GIS
- Offshore
- Environmental
---

---
api_specs:
- filename: reso-entityevent-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Entityevent API
  slug: reso-entityevent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-entityevent-api-openapi.yml
- filename: reso-lookup-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Lookup API
  slug: reso-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-lookup-api-openapi.yml
- filename: reso-member-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Member API
  slug: reso-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-member-api-openapi.yml
- filename: reso-property-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Property API
  slug: reso-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-property-api-openapi.yml
- filename: reso-resourcenotfound-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Resourcenotfound API
  slug: reso-resourcenotfound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-resourcenotfound-api-openapi.yml
- filename: reso-rules-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Rules API
  slug: reso-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-rules-api-openapi.yml
- filename: reso-webhooks-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Webhooks API
  slug: reso-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-webhooks-api-openapi.yml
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
  domain: reso.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - atlassian
hosts:
- cert_expires: Feb 15 22:50:56 2027 GMT
  host: www.reso.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 06:02:19 2027 GMT
  host: tools.reso.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: services.reso.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RESO (Real Estate Standards Organization) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RESO (Real Estate Standards Organization), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RESO (Real Estate Standards Organization)
provider_slug: reso
slug: reso-domain-security
source_filename: reso-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.reso.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 22:50:56 2027 GMT\n  hsts: false\n- host: tools.reso.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 06:02:19 2027 GMT\n  hsts: false\n- host: services.reso.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: reso.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reso/security/reso-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Real Estate
- United States
- RESO
- MLS
- Property Listings
- Data Standards
- OData
- Industry Body
- IDX
- PropTech
---

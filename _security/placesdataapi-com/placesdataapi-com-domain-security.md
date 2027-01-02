---
api_specs:
- filename: placesdataapi-com-b2b-contact-enrichment-api-openapi.yml
  format: yaml
  label: PlacesData API B2B Contact Enrichment API
  slug: placesdataapi-com-b2b-contact-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-b2b-contact-enrichment-api-openapi.yml
- filename: placesdataapi-com-business-details-media-api-openapi.yml
  format: yaml
  label: PlacesData API Business Details & Media API
  slug: placesdataapi-com-business-details-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-business-details-media-api-openapi.yml
- filename: placesdataapi-com-geocoding-autocomplete-api-openapi.yml
  format: yaml
  label: PlacesData API Geocoding & Autocomplete API
  slug: placesdataapi-com-geocoding-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-geocoding-autocomplete-api-openapi.yml
- filename: placesdataapi-com-place-search-discovery-api-openapi.yml
  format: yaml
  label: PlacesData API Place Search & Discovery API
  slug: placesdataapi-com-place-search-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-place-search-discovery-api-openapi.yml
- filename: placesdataapi-com-places-api-openapi.yml
  format: yaml
  label: PlacesData API Places API
  slug: placesdataapi-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placesdataapi-com/openapi/placesdataapi-com-places-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: placesdataapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 15:48:27 2027 GMT
  host: placesdataapi.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PlacesData API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlacesData API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PlacesData API
provider_slug: placesdataapi-com
slug: placesdataapi-com-domain-security
source_filename: placesdataapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: placesdataapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 15:48:27 2027 GMT\n  hsts: false\ndomains:\n- domain: placesdataapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/placesdataapi-com/security/placesdataapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Geocoding
- Local Business Data
- Maps
- Places
- Reviews
- Lead Generation
- Data Enrichment
- MCP
- x402
---

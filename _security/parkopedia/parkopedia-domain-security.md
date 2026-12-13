---
api_specs:
- filename: parkopedia-health-api-openapi.yml
  format: yaml
  label: Parkopedia Health API
  slug: parkopedia-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkopedia/openapi/parkopedia-health-api-openapi.yml
- filename: parkopedia-ingestor-api-api-openapi.yml
  format: yaml
  label: Parkopedia Ingestor API
  slug: parkopedia-ingestor-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkopedia/openapi/parkopedia-ingestor-api-api-openapi.yml
- filename: parkopedia-photos-api-openapi.yml
  format: yaml
  label: Parkopedia Photos API
  slug: parkopedia-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkopedia/openapi/parkopedia-photos-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: parkopedia.com
  spf: true
hosts:
- cert_expires: Jan 16 02:00:22 2027 GMT
  host: business.parkopedia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Parkopedia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parkopedia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Parkopedia
provider_slug: parkopedia
slug: parkopedia-domain-security
source_filename: parkopedia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: business.parkopedia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 02:00:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: parkopedia.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parkopedia/security/parkopedia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Parking
- Connected Vehicles
- Mobility
- Mapping
- Location Data
---

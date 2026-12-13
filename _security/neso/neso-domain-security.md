---
api_specs:
- filename: neso-datastore-api-openapi.yml
  format: yaml
  label: National Energy System Operator (NESO) Datastore API
  slug: neso-datastore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neso/openapi/neso-datastore-api-openapi.yml
- filename: neso-discovery-api-openapi.yml
  format: yaml
  label: National Energy System Operator (NESO) Discovery API
  slug: neso-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neso/openapi/neso-discovery-api-openapi.yml
- filename: neso-metadata-api-openapi.yml
  format: yaml
  label: National Energy System Operator (NESO) Metadata API
  slug: neso-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neso/openapi/neso-metadata-api-openapi.yml
- filename: neso-search-api-openapi.yml
  format: yaml
  label: National Energy System Operator (NESO) Search API
  slug: neso-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neso/openapi/neso-search-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: neso.energy
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: carbonintensity.org.uk
  spf: false
hosts:
- cert_expires: Feb 24 00:00:58 2027 GMT
  host: www.neso.energy
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: api.carbonintensity.org.uk
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 27 11:16:49 2027 GMT
  host: api.neso.energy
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: National Energy System Operator (NESO) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Energy System Operator (NESO), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: National Energy System Operator (NESO)
provider_slug: neso
slug: neso-domain-security
source_filename: neso-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.neso.energy\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 00:00:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.carbonintensity.org.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: null\n- host: api.neso.energy\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 11:16:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: neso.energy\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: carbonintensity.org.uk\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neso/security/neso-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Energy
- United Kingdom
- Electricity
- Energy Markets
- Grid
- Open Data
- Carbon
- Renewables
- Gas
- Demand Response
- Carbon Intensity
---

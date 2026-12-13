---
api_specs:
- filename: nhtsa-crash-api-cases-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Cases API
  slug: nhtsa-crash-api-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-cases-api-openapi.yml
- filename: nhtsa-crash-api-crashes-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Crashes API
  slug: nhtsa-crash-api-crashes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-crashes-api-openapi.yml
- filename: nhtsa-crash-api-fars-api-openapi.yml
  format: yaml
  label: NHTSA Crash API FARS API
  slug: nhtsa-crash-api-fars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-fars-api-openapi.yml
- filename: nhtsa-crash-api-childseats-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Child Seats API
  slug: nhtsa-crash-api-childseats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-childseats-api-openapi.yml
- filename: nhtsa-crash-api-equipment-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Equipment API
  slug: nhtsa-crash-api-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-equipment-api-openapi.yml
- filename: nhtsa-crash-api-ewr-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Ewr API
  slug: nhtsa-crash-api-ewr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-ewr-api-openapi.yml
- filename: nhtsa-crash-api-foreigncampaigns-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Foreign Campaigns API
  slug: nhtsa-crash-api-foreigncampaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-foreigncampaigns-api-openapi.yml
- filename: nhtsa-crash-api-safetyissues-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Safety Issues API
  slug: nhtsa-crash-api-safetyissues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-safetyissues-api-openapi.yml
- filename: nhtsa-crash-api-tires-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Tires API
  slug: nhtsa-crash-api-tires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-tires-api-openapi.yml
- filename: nhtsa-crash-api-vehicles-api-openapi.yml
  format: yaml
  label: NHTSA Crash API Vehicles API
  slug: nhtsa-crash-api-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhtsa-crash-api/openapi/nhtsa-crash-api-vehicles-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: nhtsa.gov
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: dot.gov
  spf: true
hosts:
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: www.nhtsa.gov
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: crashviewer.nhtsa.dot.gov
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: api.nhtsa.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NHTSA Crash API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NHTSA Crash API, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: NHTSA Crash API
provider_slug: nhtsa-crash-api
slug: nhtsa-crash-api-domain-security
source_filename: nhtsa-crash-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nhtsa.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: null\n- host: crashviewer.nhtsa.dot.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: null\n- host: api.nhtsa.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nhtsa.gov\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: dot.gov\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nhtsa-crash-api/security/nhtsa-crash-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Crash Data
- Government
- NHTSA
- Traffic Safety
- Transportation
---

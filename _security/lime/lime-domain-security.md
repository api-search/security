---
api_specs:
- filename: lime-free-bike-status-api-openapi.yml
  format: yaml
  label: Lime Free Bike Status API
  slug: lime-free-bike-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lime/openapi/lime-free-bike-status-api-openapi.yml
- filename: lime-gbfs-json-api-openapi.yml
  format: yaml
  label: Lime Gbfs.json API
  slug: lime-gbfs-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lime/openapi/lime-gbfs-json-api-openapi.yml
- filename: lime-station-information-api-openapi.yml
  format: yaml
  label: Lime Station Information API
  slug: lime-station-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lime/openapi/lime-station-information-api-openapi.yml
- filename: lime-station-status-api-openapi.yml
  format: yaml
  label: Lime Station Status API
  slug: lime-station-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lime/openapi/lime-station-status-api-openapi.yml
- filename: lime-system-information-api-openapi.yml
  format: yaml
  label: Lime System Information API
  slug: lime-system-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lime/openapi/lime-system-information-api-openapi.yml
- filename: lime-vehicle-types-api-openapi.yml
  format: yaml
  label: Lime Vehicle Types API
  slug: lime-vehicle-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lime/openapi/lime-vehicle-types-api-openapi.yml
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
  domain: li.me
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 21 09:58:34 2027 GMT
  host: www.li.me
  hsts: null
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lime Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lime, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lime
provider_slug: lime
slug: lime-domain-security
source_filename: lime-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.li.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 09:58:34 2027 GMT\n  hsts: null\ndomains:\n- domain: li.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lime/security/lime-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Shared Mobility
- Micromobility
- Electric Scooters
- Electric Bikes
- E-Bikes
- E-Scooter
- Transportation
- Urban Mobility
- GBFS
- MDS
- Smart Cities
- Transit
- Mobility
---

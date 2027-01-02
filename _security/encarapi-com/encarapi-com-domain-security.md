---
api_specs:
- filename: encarapi-com-archive-api-openapi.yml
  format: yaml
  label: encarapi-com Archive API
  slug: encarapi-com-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encarapi-com/openapi/encarapi-com-archive-api-openapi.yml
- filename: encarapi-com-catalog-api-openapi.yml
  format: yaml
  label: encarapi-com Catalog API
  slug: encarapi-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encarapi-com/openapi/encarapi-com-catalog-api-openapi.yml
- filename: encarapi-com-discovery-api-openapi.yml
  format: yaml
  label: encarapi-com Discovery API
  slug: encarapi-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encarapi-com/openapi/encarapi-com-discovery-api-openapi.yml
- filename: encarapi-com-equipment-api-openapi.yml
  format: yaml
  label: encarapi-com Equipment API
  slug: encarapi-com-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encarapi-com/openapi/encarapi-com-equipment-api-openapi.yml
- filename: encarapi-com-leasing-api-openapi.yml
  format: yaml
  label: encarapi-com Leasing API
  slug: encarapi-com-leasing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encarapi-com/openapi/encarapi-com-leasing-api-openapi.yml
- filename: encarapi-com-sync-api-openapi.yml
  format: yaml
  label: encarapi-com Sync API
  slug: encarapi-com-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encarapi-com/openapi/encarapi-com-sync-api-openapi.yml
- filename: encarapi-com-taxonomy-api-openapi.yml
  format: yaml
  label: encarapi-com Taxonomy API
  slug: encarapi-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encarapi-com/openapi/encarapi-com-taxonomy-api-openapi.yml
- filename: encarapi-com-trucks-api-openapi.yml
  format: yaml
  label: encarapi-com Trucks API
  slug: encarapi-com-trucks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encarapi-com/openapi/encarapi-com-trucks-api-openapi.yml
- filename: encarapi-com-vehicle-api-openapi.yml
  format: yaml
  label: encarapi-com Vehicle API
  slug: encarapi-com-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encarapi-com/openapi/encarapi-com-vehicle-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: encarapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 00:21:38 2027 GMT
  host: encarapi.com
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
- cert_expires: Jan 30 00:21:38 2027 GMT
  host: api.encarapi.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: encarapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for encarapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: encarapi-com
provider_slug: encarapi-com
slug: encarapi-com-domain-security
source_filename: encarapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: encarapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 00:21:38 2027 GMT\n  hsts: false\n- host: api.encarapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 00:21:38 2027 GMT\n  hsts: null\ndomains:\n- domain: encarapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/encarapi-com/security/encarapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automotive
- Data
- Korean
- Cars
---

---
api_specs:
- filename: landytech-analytics-api-openapi.yml
  format: yaml
  label: Landytech Analytics API
  slug: landytech-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-analytics-api-openapi.yml
- filename: landytech-entity-api-openapi.yml
  format: yaml
  label: Landytech Entity API
  slug: landytech-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-entity-api-openapi.yml
- filename: landytech-position-api-openapi.yml
  format: yaml
  label: Landytech Position API
  slug: landytech-position-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-position-api-openapi.yml
- filename: landytech-transaction-api-openapi.yml
  format: yaml
  label: Landytech Transaction API
  slug: landytech-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-transaction-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: landytech.com
  spf: true
hosts:
- cert_expires: Feb 11 22:00:15 2027 GMT
  host: www.landytech.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Landytech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Landytech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Landytech
provider_slug: landytech
slug: landytech-domain-security
source_filename: landytech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.landytech.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:00:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: landytech.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/landytech/security/landytech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Investment
- Wealth Management
- Asset Aggregation
- Financial Technology
---

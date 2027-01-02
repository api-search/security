---
api_specs:
- filename: stat-fi-calendar-api-openapi.yml
  format: yaml
  label: Statistics Finland Calendar API
  slug: stat-fi-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-calendar-api-openapi.yml
- filename: stat-fi-capabilities-api-openapi.yml
  format: yaml
  label: Statistics Finland Capabilities API
  slug: stat-fi-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-capabilities-api-openapi.yml
- filename: stat-fi-classificationfamilies-api-openapi.yml
  format: yaml
  label: Statistics Finland Classification Families API
  slug: stat-fi-classificationfamilies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-classificationfamilies-api-openapi.yml
- filename: stat-fi-classifications-api-openapi.yml
  format: yaml
  label: Statistics Finland Classifications API
  slug: stat-fi-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-classifications-api-openapi.yml
- filename: stat-fi-classificationseries-api-openapi.yml
  format: yaml
  label: Statistics Finland Classification Series API
  slug: stat-fi-classificationseries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-classificationseries-api-openapi.yml
- filename: stat-fi-correspondencetables-api-openapi.yml
  format: yaml
  label: Statistics Finland Correspondence Tables API
  slug: stat-fi-correspondencetables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-correspondencetables-api-openapi.yml
- filename: stat-fi-current-api-openapi.yml
  format: yaml
  label: Statistics Finland Current API
  slug: stat-fi-current-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-current-api-openapi.yml
- filename: stat-fi-data-api-openapi.yml
  format: yaml
  label: Statistics Finland Data API
  slug: stat-fi-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-data-api-openapi.yml
- filename: stat-fi-databases-api-openapi.yml
  format: yaml
  label: Statistics Finland Databases API
  slug: stat-fi-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-databases-api-openapi.yml
- filename: stat-fi-features-api-openapi.yml
  format: yaml
  label: Statistics Finland Features API
  slug: stat-fi-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-features-api-openapi.yml
- filename: stat-fi-metadata-api-openapi.yml
  format: yaml
  label: Statistics Finland Metadata API
  slug: stat-fi-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-metadata-api-openapi.yml
- filename: stat-fi-publications-api-openapi.yml
  format: yaml
  label: Statistics Finland Publications API
  slug: stat-fi-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-publications-api-openapi.yml
- filename: stat-fi-repairstate-api-openapi.yml
  format: yaml
  label: Statistics Finland Repair State API
  slug: stat-fi-repairstate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-repairstate-api-openapi.yml
- filename: stat-fi-search-api-openapi.yml
  format: yaml
  label: Statistics Finland Search API
  slug: stat-fi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-search-api-openapi.yml
- filename: stat-fi-tables-api-openapi.yml
  format: yaml
  label: Statistics Finland Tables API
  slug: stat-fi-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-fi/openapi/stat-fi-tables-api-openapi.yml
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
  domain: stat.fi
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
hosts:
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: stat.fi
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: pxdata.stat.fi
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 23 23:59:59 2027 GMT
  host: geo.stat.fi
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Statistics Finland Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Statistics Finland, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Statistics Finland
provider_slug: stat-fi
slug: stat-fi-domain-security
source_filename: stat-fi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stat.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: pxdata.stat.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: false\n- host: geo.stat.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: stat.fi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stat-fi/security/stat-fi-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Government
- Statistics
- Open Data
- Finland
- Geospatial
- OGC
- PX Web
---

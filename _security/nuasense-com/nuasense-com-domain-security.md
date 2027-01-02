---
api_specs:
- filename: nuasense-com-analysis-analysis-api-openapi.yml
  format: yaml
  label: NuaSense Analysis Analysis API
  slug: nuasense-com-analysis-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuasense-com/openapi/nuasense-com-analysis-analysis-api-openapi.yml
- filename: nuasense-com-analysis-demand-api-openapi.yml
  format: yaml
  label: NuaSense Analysis Demand API
  slug: nuasense-com-analysis-demand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuasense-com/openapi/nuasense-com-analysis-demand-api-openapi.yml
- filename: nuasense-com-analysis-news-api-openapi.yml
  format: yaml
  label: NuaSense Analysis News API
  slug: nuasense-com-analysis-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuasense-com/openapi/nuasense-com-analysis-news-api-openapi.yml
- filename: nuasense-com-analysis-prices-api-openapi.yml
  format: yaml
  label: NuaSense Analysis Prices API
  slug: nuasense-com-analysis-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuasense-com/openapi/nuasense-com-analysis-prices-api-openapi.yml
- filename: nuasense-com-catalog-api-openapi.yml
  format: yaml
  label: NuaSense Catalog API
  slug: nuasense-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuasense-com/openapi/nuasense-com-catalog-api-openapi.yml
- filename: nuasense-com-farm-api-openapi.yml
  format: yaml
  label: NuaSense Farm API
  slug: nuasense-com-farm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuasense-com/openapi/nuasense-com-farm-api-openapi.yml
- filename: nuasense-com-market-api-openapi.yml
  format: yaml
  label: NuaSense Market API
  slug: nuasense-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuasense-com/openapi/nuasense-com-market-api-openapi.yml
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
  domain: nuasense.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb  1 05:57:06 2027 GMT
  host: nuasense.com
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
- cert_expires: Feb 21 08:11:35 2027 GMT
  host: api.nuasense.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NuaSense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NuaSense, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: NuaSense
provider_slug: nuasense-com
slug: nuasense-com-domain-security
source_filename: nuasense-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nuasense.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 05:57:06 2027 GMT\n  hsts: false\n- host: api.nuasense.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 08:11:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nuasense.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nuasense-com/security/nuasense-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agriculture
- IoT
- Sensors
- Data Analytics
- Kenya
- Company
---

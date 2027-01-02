---
api_specs:
- filename: chrometrends-com-capabilities-api-openapi.yml
  format: yaml
  label: ChromeTrends Capabilities API
  slug: chrometrends-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-capabilities-api-openapi.yml
- filename: chrometrends-com-compare-api-openapi.yml
  format: yaml
  label: ChromeTrends Compare API
  slug: chrometrends-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-compare-api-openapi.yml
- filename: chrometrends-com-listing-api-openapi.yml
  format: yaml
  label: ChromeTrends Listing API
  slug: chrometrends-com-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-listing-api-openapi.yml
- filename: chrometrends-com-market-api-openapi.yml
  format: yaml
  label: ChromeTrends Market API
  slug: chrometrends-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-market-api-openapi.yml
- filename: chrometrends-com-plans-api-openapi.yml
  format: yaml
  label: ChromeTrends Plans API
  slug: chrometrends-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-plans-api-openapi.yml
- filename: chrometrends-com-report-api-openapi.yml
  format: yaml
  label: ChromeTrends Report API
  slug: chrometrends-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-report-api-openapi.yml
- filename: chrometrends-com-sample-api-openapi.yml
  format: yaml
  label: ChromeTrends Sample API
  slug: chrometrends-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-sample-api-openapi.yml
- filename: chrometrends-com-screen-api-openapi.yml
  format: yaml
  label: ChromeTrends Screen API
  slug: chrometrends-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-screen-api-openapi.yml
- filename: chrometrends-com-search-api-openapi.yml
  format: yaml
  label: ChromeTrends Search API
  slug: chrometrends-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chrometrends-com/openapi/chrometrends-com-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chrometrends.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 16:16:35 2027 GMT
  host: chrometrends.com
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
name: ChromeTrends Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChromeTrends, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ChromeTrends
provider_slug: chrometrends-com
slug: chrometrends-com-domain-security
source_filename: chrometrends-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chrometrends.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 16:16:35 2027 GMT\n  hsts: false\ndomains:\n- domain: chrometrends.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chrometrends-com/security/chrometrends-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Extensions
- Trends
- API
---

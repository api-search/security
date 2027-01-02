---
api_specs:
- filename: viralquery-com-api-keys-api-openapi.yml
  format: yaml
  label: ViralQuery Api Keys API
  slug: viralquery-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-api-keys-api-openapi.yml
- filename: viralquery-com-events-api-openapi.yml
  format: yaml
  label: ViralQuery Events API
  slug: viralquery-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-events-api-openapi.yml
- filename: viralquery-com-health-api-openapi.yml
  format: yaml
  label: ViralQuery Health API
  slug: viralquery-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-health-api-openapi.yml
- filename: viralquery-com-hooks-api-openapi.yml
  format: yaml
  label: ViralQuery Hooks API
  slug: viralquery-com-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-hooks-api-openapi.yml
- filename: viralquery-com-library-api-openapi.yml
  format: yaml
  label: ViralQuery Library API
  slug: viralquery-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-library-api-openapi.yml
- filename: viralquery-com-outliers-api-openapi.yml
  format: yaml
  label: ViralQuery Outliers API
  slug: viralquery-com-outliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-outliers-api-openapi.yml
- filename: viralquery-com-pricing-api-openapi.yml
  format: yaml
  label: ViralQuery Pricing API
  slug: viralquery-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-pricing-api-openapi.yml
- filename: viralquery-com-rules-api-openapi.yml
  format: yaml
  label: ViralQuery Rules API
  slug: viralquery-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-rules-api-openapi.yml
- filename: viralquery-com-scrolls-api-openapi.yml
  format: yaml
  label: ViralQuery Scrolls API
  slug: viralquery-com-scrolls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-scrolls-api-openapi.yml
- filename: viralquery-com-subscribe-api-openapi.yml
  format: yaml
  label: ViralQuery Subscribe API
  slug: viralquery-com-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-subscribe-api-openapi.yml
- filename: viralquery-com-trends-api-openapi.yml
  format: yaml
  label: ViralQuery Trends API
  slug: viralquery-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-trends-api-openapi.yml
- filename: viralquery-com-usage-api-openapi.yml
  format: yaml
  label: ViralQuery Usage API
  slug: viralquery-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-usage-api-openapi.yml
- filename: viralquery-com-workspace-api-openapi.yml
  format: yaml
  label: ViralQuery Workspace API
  slug: viralquery-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-workspace-api-openapi.yml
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
  domain: viralquery.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 12:14:24 2027 GMT
  host: viralquery.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 11:07:34 2027 GMT
  host: api.viralquery.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: ViralQuery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ViralQuery, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: ViralQuery
provider_slug: viralquery-com
slug: viralquery-com-domain-security
source_filename: viralquery-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: viralquery.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:14:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.viralquery.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:07:34 2027 GMT\n  hsts: null\ndomains:\n- domain: viralquery.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/viralquery-com/security/viralquery-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video-Research
- Agent Tools
- Content inspiration
---

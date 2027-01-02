---
api_specs:
- filename: contactlint-com-openapi.json
  format: json
  label: ContactLint API
  slug: contactlint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-openapi.json
- filename: contactlint-com-demo-api-openapi.yml
  format: yaml
  label: contactlint-com Demo API
  slug: contactlint-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-demo-api-openapi.yml
- filename: contactlint-com-demo-preview-api-openapi.yml
  format: yaml
  label: contactlint-com Demo Preview API
  slug: contactlint-com-demo-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-demo-preview-api-openapi.yml
- filename: contactlint-com-demo-preview-rotation-api-openapi.yml
  format: yaml
  label: contactlint-com Demo Preview Rotation API
  slug: contactlint-com-demo-preview-rotation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-demo-preview-rotation-api-openapi.yml
- filename: contactlint-com-domain-api-openapi.yml
  format: yaml
  label: contactlint-com Domain API
  slug: contactlint-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-domain-api-openapi.yml
- filename: contactlint-com-go-api-openapi.yml
  format: yaml
  label: contactlint-com Go API
  slug: contactlint-com-go-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-go-api-openapi.yml
- filename: contactlint-com-health-api-openapi.yml
  format: yaml
  label: contactlint-com Health API
  slug: contactlint-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-health-api-openapi.yml
- filename: contactlint-com-lookup-api-openapi.yml
  format: yaml
  label: contactlint-com Lookup API
  slug: contactlint-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-lookup-api-openapi.yml
- filename: contactlint-com-metrics-api-openapi.yml
  format: yaml
  label: contactlint-com Metrics API
  slug: contactlint-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-metrics-api-openapi.yml
- filename: contactlint-com-monitor-api-openapi.yml
  format: yaml
  label: contactlint-com Monitor API
  slug: contactlint-com-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-monitor-api-openapi.yml
- filename: contactlint-com-payment-change-check-api-openapi.yml
  format: yaml
  label: contactlint-com Payment Change Check API
  slug: contactlint-com-payment-change-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-payment-change-check-api-openapi.yml
- filename: contactlint-com-report-api-openapi.yml
  format: yaml
  label: contactlint-com Report API
  slug: contactlint-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-report-api-openapi.yml
- filename: contactlint-com-reports-api-openapi.yml
  format: yaml
  label: contactlint-com Reports API
  slug: contactlint-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-reports-api-openapi.yml
- filename: contactlint-com-robots-txt-api-openapi.yml
  format: yaml
  label: contactlint-com Robots.txt API
  slug: contactlint-com-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-robots-txt-api-openapi.yml
- filename: contactlint-com-sitemap-xml-api-openapi.yml
  format: yaml
  label: contactlint-com Sitemap.xml API
  slug: contactlint-com-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactlint-com/openapi/contactlint-com-sitemap-xml-api-openapi.yml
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
  domain: contactlint.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 03:13:23 2027 GMT
  host: contactlint.com
  hsts: true
  hsts_max_age: 31536000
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
name: contactlint-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for contactlint-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: contactlint-com
provider_slug: contactlint-com
slug: contactlint-com-domain-security
source_filename: contactlint-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contactlint.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:13:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: contactlint.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contactlint-com/security/contactlint-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Verification
- Phone Validation
- MCP
- Developer Tools
- Company
---

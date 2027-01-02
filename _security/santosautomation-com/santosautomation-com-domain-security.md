---
api_specs:
- filename: santosautomation-com-agent-readiness-api-openapi.yml
  format: yaml
  label: santosautomation-com Agent Readiness API
  slug: santosautomation-com-agent-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-agent-readiness-api-openapi.yml
- filename: santosautomation-com-content-extraction-api-openapi.yml
  format: yaml
  label: santosautomation-com Content Extraction API
  slug: santosautomation-com-content-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-content-extraction-api-openapi.yml
- filename: santosautomation-com-deep-page-audit-api-openapi.yml
  format: yaml
  label: santosautomation-com Deep Page Audit API
  slug: santosautomation-com-deep-page-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-deep-page-audit-api-openapi.yml
- filename: santosautomation-com-deep-website-intelligence-api-openapi.yml
  format: yaml
  label: santosautomation-com Deep Website Intelligence API
  slug: santosautomation-com-deep-website-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-deep-website-intelligence-api-openapi.yml
- filename: santosautomation-com-feed-parser-api-openapi.yml
  format: yaml
  label: santosautomation-com Feed Parser API
  slug: santosautomation-com-feed-parser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-feed-parser-api-openapi.yml
- filename: santosautomation-com-free-tools-api-openapi.yml
  format: yaml
  label: santosautomation-com Free Tools API
  slug: santosautomation-com-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-free-tools-api-openapi.yml
- filename: santosautomation-com-link-map-api-openapi.yml
  format: yaml
  label: santosautomation-com Link Map API
  slug: santosautomation-com-link-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-link-map-api-openapi.yml
- filename: santosautomation-com-quick-intelligence-api-openapi.yml
  format: yaml
  label: santosautomation-com Quick Intelligence API
  slug: santosautomation-com-quick-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-quick-intelligence-api-openapi.yml
- filename: santosautomation-com-safe-fetch-api-openapi.yml
  format: yaml
  label: santosautomation-com Safe Fetch API
  slug: santosautomation-com-safe-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-safe-fetch-api-openapi.yml
- filename: santosautomation-com-screenshot-pdf-render-api-openapi.yml
  format: yaml
  label: santosautomation-com Screenshot & PDF Render API
  slug: santosautomation-com-screenshot-pdf-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-screenshot-pdf-render-api-openapi.yml
- filename: santosautomation-com-structured-extraction-api-openapi.yml
  format: yaml
  label: santosautomation-com Structured Extraction API
  slug: santosautomation-com-structured-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-structured-extraction-api-openapi.yml
- filename: santosautomation-com-summarizer-api-openapi.yml
  format: yaml
  label: santosautomation-com Summarizer API
  slug: santosautomation-com-summarizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-summarizer-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: santosautomation.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 00:22:10 2027 GMT
  host: santosautomation.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 00:52:31 2027 GMT
  host: www.santosautomation.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 00:53:44 2027 GMT
  host: api.santosautomation.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: santosautomation-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for santosautomation-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: santosautomation-com
provider_slug: santosautomation-com
slug: santosautomation-com-domain-security
source_filename: santosautomation-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: santosautomation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 00:22:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.santosautomation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 00:52:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.santosautomation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 00:53:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: santosautomation.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/santosautomation-com/security/santosautomation-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Automation
- Website Intelligence
- Agent Readiness
- OpenAPI
- Security
---

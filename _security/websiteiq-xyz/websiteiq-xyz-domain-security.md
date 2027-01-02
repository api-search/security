---
api_specs:
- filename: websiteiq-xyz-checks-api-openapi.yml
  format: yaml
  label: WebsiteIQ Checks API
  slug: websiteiq-xyz-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-checks-api-openapi.yml
- filename: websiteiq-xyz-contact-api-openapi.yml
  format: yaml
  label: WebsiteIQ Contact API
  slug: websiteiq-xyz-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-contact-api-openapi.yml
- filename: websiteiq-xyz-estimate-api-openapi.yml
  format: yaml
  label: WebsiteIQ Estimate API
  slug: websiteiq-xyz-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-estimate-api-openapi.yml
- filename: websiteiq-xyz-health-api-openapi.yml
  format: yaml
  label: WebsiteIQ Health API
  slug: websiteiq-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-health-api-openapi.yml
- filename: websiteiq-xyz-intake-api-openapi.yml
  format: yaml
  label: WebsiteIQ Intake API
  slug: websiteiq-xyz-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-intake-api-openapi.yml
- filename: websiteiq-xyz-paid-audits-api-openapi.yml
  format: yaml
  label: WebsiteIQ Paid Audits API
  slug: websiteiq-xyz-paid-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-paid-audits-api-openapi.yml
- filename: websiteiq-xyz-report-api-openapi.yml
  format: yaml
  label: WebsiteIQ Report API
  slug: websiteiq-xyz-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-report-api-openapi.yml
- filename: websiteiq-xyz-stats-api-openapi.yml
  format: yaml
  label: WebsiteIQ Stats API
  slug: websiteiq-xyz-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-stats-api-openapi.yml
- filename: websiteiq-xyz-status-api-openapi.yml
  format: yaml
  label: WebsiteIQ Status API
  slug: websiteiq-xyz-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-status-api-openapi.yml
- filename: websiteiq-xyz-websiteiq-audit-api-api-openapi.yml
  format: yaml
  label: WebsiteIQ WebsiteIQ Audit API
  slug: websiteiq-xyz-websiteiq-audit-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-websiteiq-audit-api-api-openapi.yml
- filename: websiteiq-xyz-x402-api-openapi.yml
  format: yaml
  label: WebsiteIQ X402 API
  slug: websiteiq-xyz-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: websiteiq.xyz
    published: true
  dnssec: true
  dnssec_validated: true
  domain: websiteiq.xyz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 02:58:32 2027 GMT
  host: websiteiq.xyz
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
name: WebsiteIQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WebsiteIQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: WebsiteIQ
provider_slug: websiteiq-xyz
slug: websiteiq-xyz-domain-security
source_filename: websiteiq-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: websiteiq.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 02:58:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: websiteiq.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: websiteiq.xyz\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/websiteiq-xyz/security/websiteiq-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- SEO
- Auditing
- Technical
- Machine-Discovery
---

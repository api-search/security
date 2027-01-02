---
api_specs:
- filename: ransomware-tracker-com-batch-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Batch API
  slug: ransomware-tracker-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-batch-api-openapi.yml
- filename: ransomware-tracker-com-bulk-check-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Bulk Check API
  slug: ransomware-tracker-com-bulk-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-bulk-check-api-openapi.yml
- filename: ransomware-tracker-com-cve-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Cve API
  slug: ransomware-tracker-com-cve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-cve-api-openapi.yml
- filename: ransomware-tracker-com-cve-batch-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Cve Batch API
  slug: ransomware-tracker-com-cve-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-cve-batch-api-openapi.yml
- filename: ransomware-tracker-com-group-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Group API
  slug: ransomware-tracker-com-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-group-api-openapi.yml
- filename: ransomware-tracker-com-group-intel-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Group Intel API
  slug: ransomware-tracker-com-group-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-group-intel-api-openapi.yml
- filename: ransomware-tracker-com-indicator-batch-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Indicator Batch API
  slug: ransomware-tracker-com-indicator-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-indicator-batch-api-openapi.yml
- filename: ransomware-tracker-com-indicator-check-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Indicator Check API
  slug: ransomware-tracker-com-indicator-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-indicator-check-api-openapi.yml
- filename: ransomware-tracker-com-lookup-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Lookup API
  slug: ransomware-tracker-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-lookup-api-openapi.yml
- filename: ransomware-tracker-com-recent-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Recent API
  slug: ransomware-tracker-com-recent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-recent-api-openapi.yml
- filename: ransomware-tracker-com-vendor-report-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Vendor Report API
  slug: ransomware-tracker-com-vendor-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-vendor-report-api-openapi.yml
- filename: ransomware-tracker-com-watch-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Watch API
  slug: ransomware-tracker-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-watch-api-openapi.yml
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
  domain: ransomware-tracker.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 06:53:50 2027 GMT
  host: ransomware-tracker.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  8 06:53:50 2027 GMT
  host: api.ransomware-tracker.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dragons Eye Ransomware Tracker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dragons Eye Ransomware Tracker, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dragons Eye Ransomware Tracker
provider_slug: ransomware-tracker-com
slug: ransomware-tracker-com-domain-security
source_filename: ransomware-tracker-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ransomware-tracker.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:53:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ransomware-tracker.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:53:50 2027 GMT\n  hsts: false\ndomains:\n- domain: ransomware-tracker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ransomware-tracker-com/security/ransomware-tracker-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Ransomware
- Threat Intelligence
- Cybersecurity
- Public Data
- Analytics
- Company
---

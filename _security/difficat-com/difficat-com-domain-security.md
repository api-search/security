---
api_specs:
- filename: difficat-com-balance-api-openapi.yml
  format: yaml
  label: DiffiCat Balance API
  slug: difficat-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/difficat-com/openapi/difficat-com-balance-api-openapi.yml
- filename: difficat-com-compares-api-openapi.yml
  format: yaml
  label: DiffiCat Compares API
  slug: difficat-com-compares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/difficat-com/openapi/difficat-com-compares-api-openapi.yml
- filename: difficat-com-discover-api-openapi.yml
  format: yaml
  label: DiffiCat Discover API
  slug: difficat-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/difficat-com/openapi/difficat-com-discover-api-openapi.yml
- filename: difficat-com-feedback-api-openapi.yml
  format: yaml
  label: DiffiCat Feedback API
  slug: difficat-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/difficat-com/openapi/difficat-com-feedback-api-openapi.yml
- filename: difficat-com-jobs-api-openapi.yml
  format: yaml
  label: DiffiCat Jobs API
  slug: difficat-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/difficat-com/openapi/difficat-com-jobs-api-openapi.yml
- filename: difficat-com-screenshots-api-openapi.yml
  format: yaml
  label: DiffiCat Screenshots API
  slug: difficat-com-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/difficat-com/openapi/difficat-com-screenshots-api-openapi.yml
- filename: difficat-com-snapshots-api-openapi.yml
  format: yaml
  label: DiffiCat Snapshots API
  slug: difficat-com-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/difficat-com/openapi/difficat-com-snapshots-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:caa@difficat.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: difficat.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 16:02:05 2027 GMT
  host: difficat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 18:03:37 2027 GMT
  host: app.difficat.com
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
name: DiffiCat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DiffiCat, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: DiffiCat
provider_slug: difficat-com
slug: difficat-com-domain-security
source_filename: difficat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: difficat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 16:02:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.difficat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 18:03:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: difficat.com\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:caa@difficat.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/difficat-com/security/difficat-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Website Migration
- Visual Regression
- Testing
- QA
- SEO
- MCP
- AI Agents
- x402
---

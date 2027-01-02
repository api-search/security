---
api_specs:
- filename: sanctionskit-batches-and-files-api-openapi.yml
  format: yaml
  label: SanctionsKit Batches and files API
  slug: sanctionskit-batches-and-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-batches-and-files-api-openapi.yml
- filename: sanctionskit-counterparties-api-openapi.yml
  format: yaml
  label: SanctionsKit Counterparties API
  slug: sanctionskit-counterparties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-counterparties-api-openapi.yml
- filename: sanctionskit-monitoring-api-openapi.yml
  format: yaml
  label: SanctionsKit Monitoring API
  slug: sanctionskit-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-monitoring-api-openapi.yml
- filename: sanctionskit-reports-api-openapi.yml
  format: yaml
  label: SanctionsKit Reports API
  slug: sanctionskit-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-reports-api-openapi.yml
- filename: sanctionskit-review-evidence-api-openapi.yml
  format: yaml
  label: SanctionsKit Review evidence API
  slug: sanctionskit-review-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-review-evidence-api-openapi.yml
- filename: sanctionskit-screening-and-evidence-api-openapi.yml
  format: yaml
  label: SanctionsKit Screening and evidence API
  slug: sanctionskit-screening-and-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-screening-and-evidence-api-openapi.yml
- filename: sanctionskit-screening-policies-api-openapi.yml
  format: yaml
  label: SanctionsKit Screening policies API
  slug: sanctionskit-screening-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-screening-policies-api-openapi.yml
- filename: sanctionskit-source-discovery-api-openapi.yml
  format: yaml
  label: SanctionsKit Source discovery API
  slug: sanctionskit-source-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-source-discovery-api-openapi.yml
- filename: sanctionskit-usage-api-openapi.yml
  format: yaml
  label: SanctionsKit Usage API
  slug: sanctionskit-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-usage-api-openapi.yml
- filename: sanctionskit-webhooks-api-openapi.yml
  format: yaml
  label: SanctionsKit Webhooks API
  slug: sanctionskit-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sanctionskit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - postman
hosts:
- cert_expires: Feb 19 02:38:44 2027 GMT
  host: www.sanctionskit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SanctionsKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SanctionsKit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SanctionsKit
provider_slug: sanctionskit
slug: sanctionskit-domain-security
source_filename: sanctionskit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sanctionskit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 02:38:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sanctionskit.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sanctionskit/security/sanctionskit-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Sanctions
- Compliance
- Screening
- Fintech
---

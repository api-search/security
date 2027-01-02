---
api_specs:
- filename: levers-ai-features-api-openapi.yml
  format: yaml
  label: Levers AI Features API
  slug: levers-ai-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-ai-features-api-openapi.yml
- filename: levers-call-data-api-openapi.yml
  format: yaml
  label: Levers Call Data API
  slug: levers-call-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-call-data-api-openapi.yml
- filename: levers-contact-api-openapi.yml
  format: yaml
  label: Levers Contact API
  slug: levers-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-contact-api-openapi.yml
- filename: levers-invoice-api-openapi.yml
  format: yaml
  label: Levers Invoice API
  slug: levers-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-invoice-api-openapi.yml
- filename: levers-nhc-api-openapi.yml
  format: yaml
  label: Levers Nhc API
  slug: levers-nhc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-nhc-api-openapi.yml
- filename: levers-phone-calls-api-openapi.yml
  format: yaml
  label: Levers Phone Calls API
  slug: levers-phone-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-phone-calls-api-openapi.yml
- filename: levers-public-api-openapi.yml
  format: yaml
  label: Levers Public API
  slug: levers-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: uselevers.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Jan 30 19:48:09 2027 GMT
  host: uselevers.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Levers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Levers, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Levers
provider_slug: levers
slug: levers-domain-security
source_filename: levers-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uselevers.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:48:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: uselevers.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/levers/security/levers-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Accounts Receivable
- Collection
- B2B Payments
- Fintech
- Bank Reconciliation
- Webhook
- Artificial Intelligence
---

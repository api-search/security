---
api_specs:
- filename: piloxa-com-check-api-openapi.yml
  format: yaml
  label: Piloxa Check API
  slug: piloxa-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piloxa-com/openapi/piloxa-com-check-api-openapi.yml
- filename: piloxa-com-letters-api-openapi.yml
  format: yaml
  label: Piloxa Letters API
  slug: piloxa-com-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piloxa-com/openapi/piloxa-com-letters-api-openapi.yml
- filename: piloxa-com-quote-api-openapi.yml
  format: yaml
  label: Piloxa Quote API
  slug: piloxa-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piloxa-com/openapi/piloxa-com-quote-api-openapi.yml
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
  domain: piloxa.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 16:25:31 2027 GMT
  host: piloxa.com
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
name: Piloxa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Piloxa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Piloxa
provider_slug: piloxa-com
slug: piloxa-com-domain-security
source_filename: piloxa-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: piloxa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:25:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: piloxa.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/piloxa-com/security/piloxa-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Mail
- Certified
- Developers
---

---
api_specs:
- filename: flinks-connect-api-openapi.yml
  format: yaml
  label: Flinks Connect API
  slug: flinks-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flinks/openapi/flinks-connect-api-openapi.yml
- filename: flinks-enrich-api-openapi.yml
  format: yaml
  label: Flinks Enrich API
  slug: flinks-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flinks/openapi/flinks-enrich-api-openapi.yml
- filename: flinks-authorization-api-openapi.yml
  format: yaml
  label: Flinks Authorization API
  slug: flinks-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flinks/openapi/flinks-authorization-api-openapi.yml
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
  domain: flinks.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 27 02:10:16 2027 GMT
  host: flinks.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 21:05:55 2027 GMT
  host: docs.flinks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Flinks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flinks, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Flinks
provider_slug: flinks
slug: flinks-domain-security
source_filename: flinks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flinks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 02:10:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.flinks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 21:05:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flinks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flinks/security/flinks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Data
- Open Banking
- Bank Aggregation
- Fintech
- Canada
---

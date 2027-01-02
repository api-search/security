---
api_specs:
- filename: form-bio-form-bio-api-api-openapi.yml
  format: yaml
  label: Form Bio Form Bio API
  slug: form-bio-form-bio-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/form-bio/openapi/form-bio-form-bio-api-api-openapi.yml
- filename: form-bio-public-api-openapi.yml
  format: yaml
  label: Form Bio Public API
  slug: form-bio-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/form-bio/openapi/form-bio-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: formbio.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 22:28:44 2027 GMT
  host: www.formbio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 05:49:16 2027 GMT
  host: docs.formbio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 18:02:05 2027 GMT
  host: cli.formbio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Form Bio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Form Bio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Form Bio
provider_slug: form-bio
slug: form-bio-domain-security
source_filename: form-bio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.formbio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 22:28:44 2027 GMT\n  hsts: false\n- host: docs.formbio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 05:49:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cli.formbio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:02:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: formbio.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/form-bio/security/form-bio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Biotechnology
- Artificial Intelligence
- Genetic Medicine
- Genome Engineering
---

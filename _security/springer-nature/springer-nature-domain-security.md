---
api_specs:
- filename: springer-nature-open-access-api-openapi.yml
  format: yaml
  label: Springer Nature Open Access API
  slug: springer-nature-open-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springer-nature/openapi/springer-nature-open-access-api-openapi.yml
- filename: springer-nature-search-api-openapi.yml
  format: yaml
  label: Springer Nature Search API
  slug: springer-nature-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springer-nature/openapi/springer-nature-search-api-openapi.yml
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
  domain: springernature.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 21 07:30:11 2027 GMT
  host: dev.springernature.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 07:30:11 2027 GMT
  host: www.springernature.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 07:18:43 2027 GMT
  host: api.springernature.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Springer Nature Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Springer Nature, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Springer Nature
provider_slug: springer-nature
slug: springer-nature-domain-security
source_filename: springer-nature-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dev.springernature.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 07:30:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.springernature.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 07:30:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.springernature.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:18:43 2027 GMT\n  hsts: null\ndomains:\n- domain: springernature.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/springer-nature/security/springer-nature-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Scholarly Publishing
- Open Access
- Research
- Scholarly Content
- Publishing
---

---
api_specs:
- filename: wolframalpha-classification-api-openapi.yml
  format: yaml
  label: Wolfram|Alpha Classification API
  slug: wolframalpha-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolframalpha/openapi/wolframalpha-classification-api-openapi.yml
- filename: wolframalpha-queries-api-openapi.yml
  format: yaml
  label: Wolfram|Alpha Queries API
  slug: wolframalpha-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolframalpha/openapi/wolframalpha-queries-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wolframalpha.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May 26 19:33:01 2027 GMT
  host: www.wolframalpha.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 26 19:33:01 2027 GMT
  host: products.wolframalpha.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 26 19:33:01 2027 GMT
  host: api.wolframalpha.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wolfram|Alpha Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wolfram|Alpha, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wolfram|Alpha
provider_slug: wolframalpha
slug: wolframalpha-domain-security
source_filename: wolframalpha-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wolframalpha.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 19:33:01 2027 GMT\n  hsts: null\n- host: products.wolframalpha.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 19:33:01 2027 GMT\n  hsts: null\n- host: api.wolframalpha.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 19:33:01 2027 GMT\n  hsts: null\ndomains:\n- domain: wolframalpha.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wolframalpha/security/wolframalpha-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Computational Knowledge
- Machine Learning
- Natural Language Processing
- Public APIs
- Search
---

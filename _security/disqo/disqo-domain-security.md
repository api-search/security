---
api_specs:
- filename: disqo-audience-api-postman.json
  format: json
  label: DISQO Audience Projects API
  slug: disqo-audience-projects-api
  spec_type: Postman
  url: https://artifacts.apis.io/disqo/postman/disqo-audience-api-postman.json
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: disqo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
  - notion
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Feb 23 19:17:54 2027 GMT
  host: www.disqo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 19:17:54 2027 GMT
  host: developer.disqo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 19:17:54 2027 GMT
  host: projects-api.audience.disqo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DISQO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DISQO, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DISQO
provider_slug: disqo
slug: disqo-domain-security
source_filename: disqo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.disqo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 19:17:54 2027 GMT\n  hsts: false\n- host: developer.disqo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 19:17:54 2027 GMT\n  hsts: false\n- host: projects-api.audience.disqo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 19:17:54 2027 GMT\n  hsts: null\ndomains:\n- domain: disqo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/disqo/security/disqo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Audiences
- Market Research
- Surveys
- Consumer Insights
- Advertising Measurement
- Panel
- Brand Lift
- Data
- Analytics
---

---
api_specs:
- filename: semsee-openapi.yml
  format: yaml
  label: Semsee Submissions API
  slug: semsee-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semsee/openapi/_original/semsee-openapi.yml
- filename: semsee-openapi.yml
  format: yaml
  label: Semsee Quotes API
  slug: semsee-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semsee/openapi/_original/semsee-openapi.yml
- filename: semsee-openapi.yml
  format: yaml
  label: Semsee Carriers API
  slug: semsee-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semsee/openapi/_original/semsee-openapi.yml
- filename: semsee-openapi.yml
  format: yaml
  label: Semsee Webhooks API
  slug: semsee-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semsee/openapi/_original/semsee-openapi.yml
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
  domain: semsee.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Jul  3 15:43:29 2027 GMT
  host: www.semsee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 14:45:27 2027 GMT
  host: semsee.com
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
name: Semsee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Semsee, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Semsee
provider_slug: semsee
slug: semsee-domain-security
source_filename: semsee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.semsee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 15:43:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: semsee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:45:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: semsee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/semsee/security/semsee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Insurtech
- Commercial Insurance
- Quoting
- Submissions
---

---
api_specs:
- filename: klaus-pubimportapi-api-openapi.yml
  format: yaml
  label: Klaus PubImportApi API
  slug: klaus-pubimportapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klaus/openapi/klaus-pubimportapi-api-openapi.yml
- filename: klaus-publicexportapi-api-openapi.yml
  format: yaml
  label: Klaus PublicExportApi API
  slug: klaus-publicexportapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klaus/openapi/klaus-publicexportapi-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: klausapp.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zendesk.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jan 18 09:05:53 2027 GMT
  host: www.klausapp.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 09:23:55 2027 GMT
  host: pub.klausapp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 13:59:53 2027 GMT
  host: yoursubdomain.zendesk.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Klaus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Klaus, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Klaus
provider_slug: klaus
slug: klaus-domain-security
source_filename: klaus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.klausapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 09:05:53 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: pub.klausapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 09:23:55 2027 GMT\n  hsts: false\n- host: yoursubdomain.zendesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 13:59:53 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: klausapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zendesk.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/klaus/security/klaus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Quality Assurance
- Customer Service
- Customer Experience
- Conversation Analytics
- Contact Center
- Coaching
- Artificial Intelligence
- Software-as-a-Service
---

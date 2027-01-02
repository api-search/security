---
api_specs:
- filename: docuseal-submissions-api-openapi.yml
  format: yaml
  label: DocuSeal Submissions API
  slug: docuseal-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docuseal/openapi/docuseal-submissions-api-openapi.yml
- filename: docuseal-submitters-api-openapi.yml
  format: yaml
  label: DocuSeal Submitters API
  slug: docuseal-submitters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docuseal/openapi/docuseal-submitters-api-openapi.yml
- filename: docuseal-templates-api-openapi.yml
  format: yaml
  label: DocuSeal Templates API
  slug: docuseal-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docuseal/openapi/docuseal-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: docuseal.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
  - postman
  - twilio
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: docuseal.eu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 22 12:13:10 2027 GMT
  host: www.docuseal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 18:20:46 2027 GMT
  host: api.docuseal.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 19:30:45 2027 GMT
  host: api.docuseal.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DocuSeal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DocuSeal, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DocuSeal
provider_slug: docuseal
slug: docuseal-domain-security
source_filename: docuseal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.docuseal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 12:13:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.docuseal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:20:46 2027 GMT\n  hsts: null\n- host: api.docuseal.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 19:30:45 2027 GMT\n  hsts: null\ndomains:\n- domain: docuseal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  - postman\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: docuseal.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docuseal/security/docuseal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- Document Management
- PDF
- Templates
- Open Source
- Webhook
- Embeddings
---

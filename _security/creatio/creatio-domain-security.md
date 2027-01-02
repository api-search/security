---
api_specs:
- filename: creatio-clear-bundles-api-openapi.yml
  format: yaml
  label: Creatio Clear Bundles API
  slug: creatio-clear-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatio/openapi/creatio-clear-bundles-api-openapi.yml
- filename: creatio-minify-content-api-openapi.yml
  format: yaml
  label: Creatio Minify Content API
  slug: creatio-minify-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatio/openapi/creatio-minify-content-api-openapi.yml
- filename: creatio-odata-api-openapi.yml
  format: yaml
  label: Creatio OData API
  slug: creatio-odata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatio/openapi/creatio-odata-api-openapi.yml
- filename: creatio-process-content-api-openapi.yml
  format: yaml
  label: Creatio Process Content API
  slug: creatio-process-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatio/openapi/creatio-process-content-api-openapi.yml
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
  domain: creatio.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - miro
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mycreatio.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 20 16:27:07 2027 GMT
  host: www.creatio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 11:06:54 2027 GMT
  host: academy.creatio.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: mycreatio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''mycreatio.c'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Creatio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Creatio, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Creatio
provider_slug: creatio
slug: creatio-domain-security
source_filename: creatio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.creatio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:27:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: academy.creatio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 11:06:54 2027 GMT\n  hsts: null\n- host: mycreatio.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''mycreatio.c'\n  hsts: null\ndomains:\n- domain: creatio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  -\
  \ miro\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mycreatio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/creatio/security/creatio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software-as-a-Service
- CRM
- No-Code
- Low-Code
- Business Process Management
- Workflow Automation
- Sales
- Marketing
- Customer Service
- OData
- AI Agents
---

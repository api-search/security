---
api_specs:
- filename: appian-export-api-openapi.yml
  format: yaml
  label: Appian Export API
  slug: appian-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appian/openapi/appian-export-api-openapi.yml
- filename: appian-import-api-openapi.yml
  format: yaml
  label: Appian Import API
  slug: appian-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appian/openapi/appian-import-api-openapi.yml
- filename: appian-inspection-api-openapi.yml
  format: yaml
  label: Appian Inspection API
  slug: appian-inspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appian/openapi/appian-inspection-api-openapi.yml
- filename: appian-packages-api-openapi.yml
  format: yaml
  label: Appian Packages API
  slug: appian-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appian/openapi/appian-packages-api-openapi.yml
- filename: appian-results-api-openapi.yml
  format: yaml
  label: Appian Results API
  slug: appian-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appian/openapi/appian-results-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: appian.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: community.appian.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 26 23:59:59 2027 GMT
  host: www.appian.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: docs.appian.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Appian Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Appian, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Appian
provider_slug: appian
slug: appian-domain-security
source_filename: appian-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: community.appian.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.appian.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.appian.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: appian.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"sectigo.com\"\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appian/security/appian-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- Business Process Management
- Enterprise Software
- Low-Code
- Process Automation
- RPA
- Workflows
---

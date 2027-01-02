---
api_specs:
- filename: leegality-api-2-2-api-openapi.yml
  format: yaml
  label: Leegality API 2.2 API
  slug: leegality-api-2-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leegality/openapi/leegality-api-2-2-api-openapi.yml
- filename: leegality-document-execution-platform-api-openapi.yml
  format: yaml
  label: Leegality Document Execution Platform API
  slug: leegality-document-execution-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leegality/openapi/leegality-document-execution-platform-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 iodef "mailto:devops@leegality.com"
  - 0 issue "amazon.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: leegality.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 06:16:04 2027 GMT
  host: www.leegality.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: docs.leegality.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.leegality.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Leegality Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leegality, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Leegality
provider_slug: leegality
slug: leegality-domain-security
source_filename: leegality-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.leegality.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 06:16:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.leegality.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: false\n- host: api.leegality.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: leegality.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 iodef \"mailto:devops@leegality.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n\
  \  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leegality/security/leegality-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- E-Signature
- eStamp
- Document Automation
- Indian Business
- Fintech
---

---
api_specs:
- filename: secureworks-authentication-api-openapi.yml
  format: yaml
  label: Secureworks Authentication API
  slug: secureworks-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureworks/openapi/secureworks-authentication-api-openapi.yml
- filename: secureworks-system-api-openapi.yml
  format: yaml
  label: Secureworks System API
  slug: secureworks-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureworks/openapi/secureworks-system-api-openapi.yml
- filename: secureworks-graph-ql-api-openapi.yml
  format: yaml
  label: Secureworks Graph QL API
  slug: secureworks-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureworks/openapi/secureworks-graph-ql-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: secureworks.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - slack
hosts:
- cert_expires: Feb  1 18:48:24 2027 GMT
  host: www.secureworks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 11 05:46:21 2027 GMT
  host: docs.taegis.secureworks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: api.ctpx.secureworks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Secureworks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Secureworks, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Secureworks
provider_slug: secureworks
slug: secureworks-domain-security
source_filename: secureworks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.secureworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 18:48:24 2027 GMT\n  hsts: null\n- host: docs.taegis.secureworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 05:46:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ctpx.secureworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: secureworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n\
  \  - google\n  - microsoft\n  - miro\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/secureworks/security/secureworks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cybersecurity
- XDR
- Threat Detection
- Security Operations
- Incident Response
- MDR
- Threat Intelligence
---

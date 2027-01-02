---
api_specs:
- filename: netskope-deviceclassification-api-openapi.yml
  format: yaml
  label: Netskope Deviceclassification API
  slug: netskope-deviceclassification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netskope/openapi/netskope-deviceclassification-api-openapi.yml
- filename: netskope-scale-api-openapi.yml
  format: yaml
  label: Netskope Scale API
  slug: netskope-scale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netskope/openapi/netskope-scale-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "amazon.com"
  - 0 issue "pki.goog"
  - 0 issuewild "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: netskope.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: May 15 17:46:28 2027 GMT
  host: www.netskope.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 19:51:29 2027 GMT
  host: docs.netskope.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Netskope Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Netskope, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Netskope
provider_slug: netskope
slug: netskope-domain-security
source_filename: netskope-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.netskope.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 17:46:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.netskope.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 19:51:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: netskope.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - zoom\n\
  \  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netskope/security/netskope-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Security
- SASE
- SSE
- CASB
- Zero Trust
- SWG
- DLP
- Cloud Security
---

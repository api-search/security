---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "entrust.net"
  - 0 issuewild "globalsign.com"
  - 0 iodef "mailto:internetadmin@msci.com"
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: msci.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - miro
  - openai
  - webex
hosts:
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: www.msci.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 30 23:59:59 2027 GMT
  host: developer.msci.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 23:59:59 2027 GMT
  host: api.msci.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MSCI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MSCI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MSCI
provider_slug: msci
slug: msci-domain-security
source_filename: msci-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.msci.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: developer.msci.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.msci.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: msci.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"entrust.net\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 iodef \"mailto:internetadmin@msci.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - miro\n  - openai\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/msci/security/msci-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Data
- Index
- ESG
- Climate
- Risk Analytics
- Real Estate
- Private Assets
- Investing
---

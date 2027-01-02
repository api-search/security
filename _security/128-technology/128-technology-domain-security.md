---
description: ''
domains:
- bimi: true
  caa:
  - 128 issue "amazon.com"
  - 128 issue "ZScaler.com"
  - 128 issue "digicert.com"
  - 128 issue "letsencrypt.org"
  - 128 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: juniper.net
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
- bimi: false
  caa:
  - 128 issue "ZScaler.com"
  - 128 issue "google.com"
  - 128 issue "Godaddy.com"
  - 128 issue "sectigo.com"
  - 128 issue "amazon.com"
  - 128 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 128technology.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: www.juniper.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 07:29:19 2027 GMT
  host: docs.128technology.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 128 Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 128 Technology, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: 128 Technology
provider_slug: 128-technology
slug: 128-technology-domain-security
source_filename: 128-technology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.juniper.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: null\n- host: docs.128technology.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:29:19 2027 GMT\n  hsts: false\ndomains:\n- domain: juniper.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"amazon.com\"\n  - 128 issue \"ZScaler.com\"\n  - 128 issue \"digicert.com\"\n  - 128 issue \"letsencrypt.org\"\n  - 128 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: 128technology.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"ZScaler.com\"\n  - 128 issue \"google.com\"\n  - 128 issue \"Godaddy.com\"\n  - 128 issue \"sectigo.com\"\n  - 128 issue \"amazon.com\"\n  - 128 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/128-technology/security/128-technology-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Networking
- SD-WAN
- Routing
- Network Management
- Session Smart Networking
- NETCONF
- YANG
- Telecommunications
- Infrastructure
---

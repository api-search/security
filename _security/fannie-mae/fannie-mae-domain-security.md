---
description: ''
domains:
- bimi: false
  caa:
  - 128 issuewild "sectigo.com"
  - '128 iodef "mailto: iso_support@fanniemae.com"'
  - 128 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fanniemae.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - openai
hosts:
- cert_expires: Jun 18 23:59:59 2027 GMT
  host: www.fanniemae.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fannie Mae Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fannie Mae, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fannie Mae
provider_slug: fannie-mae
slug: fannie-mae-domain-security
source_filename: fannie-mae-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fanniemae.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: fanniemae.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \"sectigo.com\"\n  - '128 iodef \"mailto: iso_support@fanniemae.com\"'\n  - 128 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fannie-mae/security/fannie-mae-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Housing
- Mortgage
- Finance
- Government-Sponsored Enterprise
- Fortune 100
---

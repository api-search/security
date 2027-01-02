---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "web.com"
  - 0 iodef "mailto:security@confluence.com"
  - 0 issue "confluencetrust.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: confluence.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
hosts:
- cert_expires: Jan 25 03:01:38 2027 GMT
  host: www.confluence.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Confluence Unity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Confluence Unity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Confluence Unity
provider_slug: confluence-unity
slug: confluence-unity-domain-security
source_filename: confluence-unity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.confluence.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 03:01:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: confluence.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"web.com\"\n  - 0 iodef \"mailto:security@confluence.com\"\n  - 0 issue \"confluencetrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/confluence-unity/security/confluence-unity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Asset Management
- Asset Servicing
- Financial Reporting
- Fund Administration
- Investment Management
- Performance Analytics
- Regulatory Reporting
- Software-as-a-Service
---

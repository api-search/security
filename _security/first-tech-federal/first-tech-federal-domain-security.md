---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: firsttechfed.com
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
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Mar  3 16:07:31 2027 GMT
  host: www.firsttechfed.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: First Tech Federal Credit Union Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for First Tech Federal Credit Union, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: First Tech Federal Credit Union
provider_slug: first-tech-federal
slug: first-tech-federal-domain-security
source_filename: first-tech-federal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.firsttechfed.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 16:07:31 2027 GMT\n  hsts: null\ndomains:\n- domain: firsttechfed.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/first-tech-federal/security/first-tech-federal-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Financial Services
- Banking
- United States
- Credit Union
- Open Finance
---

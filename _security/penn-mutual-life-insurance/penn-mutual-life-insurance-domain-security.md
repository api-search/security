---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pennmutual.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - postman
hosts:
- cert_expires: Jun 23 18:22:04 2027 GMT
  host: www.pennmutual.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Penn Mutual Life Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Penn Mutual Life Insurance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Penn Mutual Life Insurance
provider_slug: penn-mutual-life-insurance
slug: penn-mutual-life-insurance-domain-security
source_filename: penn-mutual-life-insurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pennmutual.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 18:22:04 2027 GMT\n  hsts: false\ndomains:\n- domain: pennmutual.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - postman\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/penn-mutual-life-insurance/security/penn-mutual-life-insurance-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Insurance
- Life Insurance
- Annuities
- Financial Services
---

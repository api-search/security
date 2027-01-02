---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "godaddy.com"
  - 0 issuewild "pki.goog"
  - 0 iodef "internetnameregistrar@abbvie.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apogeetherapeutics.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - docusign
  - miro
  - openai
hosts:
- cert_expires: May 28 23:59:59 2027 GMT
  host: apogeetherapeutics.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 28 23:59:59 2027 GMT
  host: www.apogeetherapeutics.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apogee Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apogee Therapeutics, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Apogee Therapeutics
provider_slug: apogee-therapeutics
slug: apogee-therapeutics-domain-security
source_filename: apogee-therapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apogeetherapeutics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: www.apogeetherapeutics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: apogeetherapeutics.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 iodef \"internetnameregistrar@abbvie.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - docusign\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apogee-therapeutics/security/apogee-therapeutics-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Biotechnology
- Pharmaceuticals
- Immunology
- Inflammatory Diseases
- AbbVie
---

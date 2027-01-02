---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "dtrust.de"
  - 0 issue "entrust.net"
  - 0 issue "globalsign.com"
  - 0 issue "microsoft.com"
  - 0 contactemail "caarecordaware@microsoft.com"
  - 0 iodef "mailto:domains@microsoft.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: office.com
  mta_sts: true
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - zoom
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Mar  7 17:08:16 2027 GMT
  host: forms.office.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Forms Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Forms, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: Microsoft Forms
provider_slug: microsoft-forms
slug: microsoft-forms-domain-security
source_filename: microsoft-forms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forms.office.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 17:08:16 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: office.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"dtrust.de\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"microsoft.com\"\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  - 0 iodef \"mailto:domains@microsoft.com\"\n  spf: false\n  txt_verifications:\n  - facebook\n\
  \  - google\n  - zoom\n  mx: 0\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-forms/security/microsoft-forms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Forms
- Microsoft
- Microsoft 365
- Quizzes
- Surveys
---

---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:domains-caa@creditkarma.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: creditkarma.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - twilio
  - zendesk
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: www.creditkarma.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Credit Karma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Credit Karma, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Credit Karma
provider_slug: credit-karma
slug: credit-karma-domain-security
source_filename: credit-karma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.creditkarma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: creditkarma.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:domains-caa@creditkarma.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - twilio\n  - zendesk\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/credit-karma/security/credit-karma-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fintech
- Personal Finance
- Credit Score
- Credit Monitoring
- Lending
- Consumer Finance
- Insurance
- Banking
---

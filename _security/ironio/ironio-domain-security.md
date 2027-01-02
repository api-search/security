---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: iron.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 23 06:45:48 2027 GMT
  host: www.iron.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 07:05:19 2027 GMT
  host: dev.iron.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 10:41:56 2027 GMT
  host: mq-aws-us-east-1-1.iron.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Iron.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Iron.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Iron.io
provider_slug: ironio
slug: ironio-domain-security
source_filename: ironio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iron.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:45:48 2027 GMT\n  hsts: false\n- host: dev.iron.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 07:05:19 2027 GMT\n  hsts: false\n- host: mq-aws-us-east-1-1.iron.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 22 10:41:56 2027 GMT\n  hsts: false\ndomains:\n- domain: iron.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ironio/security/ironio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Infrastructure
- Message Queue
- Serverless
- Background Jobs
- Task Processing
- Cache
- Messaging
---

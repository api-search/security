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
  domain: oneapm.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: www.oneapm.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: docs-ai.oneapm.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OneAPM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OneAPM, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OneAPM
provider_slug: oneapm
slug: oneapm-domain-security
source_filename: oneapm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.oneapm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: null\n- host: docs-ai.oneapm.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: oneapm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oneapm/security/oneapm-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Application Performance Management
- APM
- Observability
- Monitoring
- AIOps
- IT Operations
- Log Analytics
- Real User Monitoring
- Software-as-a-Service
---

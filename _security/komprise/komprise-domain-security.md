---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  - 0 iodef "mailto:it@komprise.com"
  - 0 issuewild "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: komprise.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - openai
hosts:
- cert_expires: Apr  4 15:32:36 2027 GMT
  host: www.komprise.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Komprise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Komprise, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Komprise
provider_slug: komprise
slug: komprise-domain-security
source_filename: komprise-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.komprise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 15:32:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: komprise.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 iodef \"mailto:it@komprise.com\"\n  - 0 issuewild \"godaddy.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/komprise/security/komprise-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Unstructured Data Management
- Data Management
- Data Migration
- Cloud Storage
- Data Governance
- Data Classification
- Storage
- Ai Data
---

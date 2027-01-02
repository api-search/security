---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "globalsign.com"
  - 0 iodef "mailto:core@6estates.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: 6estates.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jan  8 09:39:07 2027 GMT
  host: 6estates.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  8 09:39:07 2027 GMT
  host: llm-platform-sea.6estates.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 6Estates Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 6Estates, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: 6Estates
provider_slug: 6estates
slug: 6estates-domain-security
source_filename: 6estates-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 6estates.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 09:39:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: llm-platform-sea.6estates.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 09:39:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: 6estates.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"globalsign.com\"\n  - 0 iodef \"mailto:core@6estates.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/6estates/security/6estates-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Enterprise
- Automation
- Finance
---

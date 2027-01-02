---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:eng.devops@simbian.ai"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: simbian.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Jan 29 12:42:35 2027 GMT
  host: simbian.ai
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
name: Simbian Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simbian, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Simbian
provider_slug: simbian
slug: simbian-domain-security
source_filename: simbian-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simbian.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:42:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: simbian.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:eng.devops@simbian.ai\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simbian/security/simbian-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Security
- Self‑Improving Defense
- AI SOC
- Threat Hunt
- Pentest
- Detection Engineering
- Net Sec Ops
- MSSP
---

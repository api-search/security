---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@rightcapital.com"
  - 0 issue ";"
  - 0 issue "amazonaws.com"
  - 0 issue "comodo.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rightcapital.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
  - slack
  - stripe
hosts:
- cert_expires: Feb 11 12:46:15 2027 GMT
  host: www.rightcapital.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RightCapital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RightCapital, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RightCapital
provider_slug: rightcapital
slug: rightcapital-domain-security
source_filename: rightcapital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rightcapital.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:46:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rightcapital.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@rightcapital.com\"\n  - 0 issue \";\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodo.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rightcapital/security/rightcapital-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Financial Planning
- Wealth Management
- Advisor-Tools
- Software-as-a-Service
---

---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: www.ukimmigration.law
    published: true
  dnssec: true
  dnssec_validated: false
  domain: ukimmigration.law
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 26 18:43:02 2027 GMT
  host: ukimmigration.law
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 18:43:02 2027 GMT
  host: www.ukimmigration.law
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: UK Immigration Lawyers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UK Immigration Lawyers, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: UK Immigration Lawyers
provider_slug: ukimmigration-law
slug: ukimmigration-law-domain-security
source_filename: ukimmigration-law-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ukimmigration.law\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 18:43:02 2027 GMT\n  hsts: null\n- host: www.ukimmigration.law\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 18:43:02 2027 GMT\n  hsts: null\ndomains:\n- domain: ukimmigration.law\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.ukimmigration.law\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/ukimmigration-law/security/ukimmigration-law-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Immigration
- Law
- Legal Services
- United Kingdom
- Visa
---

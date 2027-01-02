---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kakaobank.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.kakaobank.com
  https: false
  https_record:
    present: false
- host: eng.kakaobank.com
  https: false
  https_record:
    present: false
- host: api.kakaobank.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: KakaoBank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KakaoBank, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: KakaoBank
provider_slug: kakaobank
slug: kakaobank-domain-security
source_filename: kakaobank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kakaobank.com\n  https_record:\n    present: false\n  https: false\n- host: eng.kakaobank.com\n  https_record:\n    present: false\n  https: false\n- host: api.kakaobank.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: kakaobank.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kakaobank/security/kakaobank-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Banking
- Finance
- Open Banking
- South Korea
- Fintech
- Account Management
- Transfers
- Loans
- Credit Scoring
- Mobile Banking
---

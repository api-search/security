---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "certum.pl"
  - 0 issue "elektronicznypodpis.pl"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nbp.pl
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Mar 27 10:59:39 2027 GMT
  host: api.nbp.pl
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: National Bank of Poland Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Bank of Poland, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: National Bank of Poland
provider_slug: national-bank-of-poland
slug: national-bank-of-poland-domain-security
source_filename: national-bank-of-poland-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.nbp.pl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 10:59:39 2027 GMT\n  hsts: false\ndomains:\n- domain: nbp.pl\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"certum.pl\"\n  - 0 issue \"elektronicznypodpis.pl\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-bank-of-poland/security/national-bank-of-poland-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Foreign Exchange
- Public APIs
- Exchange Rates
---

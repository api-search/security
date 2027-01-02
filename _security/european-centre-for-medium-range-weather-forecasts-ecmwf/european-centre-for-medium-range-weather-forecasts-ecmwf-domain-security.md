---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "harica.gr"
  - 0 issue "harica.gr"
  - 0 issue "amazonaws.com"
  - 0 issue "awstrust.com "
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ecmwf.int
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May 26 15:24:33 2027 GMT
  host: www.ecmwf.int
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: European Centre for Medium-Range Weather Forecasts (ECMWF) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for European Centre for Medium-Range Weather Forecasts (ECMWF), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: European Centre for Medium-Range Weather Forecasts (ECMWF)
provider_slug: european-centre-for-medium-range-weather-forecasts-ecmwf
slug: european-centre-for-medium-range-weather-forecasts-ecmwf-domain-security
source_filename: european-centre-for-medium-range-weather-forecasts-ecmwf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ecmwf.int\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 15:24:33 2027 GMT\n  hsts: false\ndomains:\n- domain: ecmwf.int\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"harica.gr\"\n  - 0 issue \"harica.gr\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"awstrust.com \"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/european-centre-for-medium-range-weather-forecasts-ecmwf/security/european-centre-for-medium-range-weather-forecasts-ecmwf-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Weather
- Forecasting
- Climate
- Research
- Supercomputing
- Organization
---

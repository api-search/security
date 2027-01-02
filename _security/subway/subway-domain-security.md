---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "\"mailto:sysadmin@subway.com\""
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: subway.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - docusign
  - facebook
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: www.subway.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Subway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Subway, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Subway
provider_slug: subway
slug: subway-domain-security
source_filename: subway-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.subway.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: subway.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"\\\"mailto:sysadmin@subway.com\\\"\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/subway/security/subway-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fast Food
- Restaurant
- Food and Beverage
- Quick Service Restaurant
- Loyalty
---

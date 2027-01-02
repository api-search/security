---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazonaws.com"
  - 0 iodef "mailto:ukdsalerts@essex.ac.uk"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ukdataservice.ac.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
hosts:
- cert_expires: Jan 31 13:57:35 2027 GMT
  host: ukdataservice.ac.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UK Data Service Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UK Data Service, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: UK Data Service
provider_slug: uk-data-service
slug: uk-data-service-domain-security
source_filename: uk-data-service-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ukdataservice.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:57:35 2027 GMT\n  hsts: false\ndomains:\n- domain: ukdataservice.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazonaws.com\"\n  - 0 iodef \"mailto:ukdsalerts@essex.ac.uk\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uk-data-service/security/uk-data-service-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data
- Research
- Education
- United Kingdom
---

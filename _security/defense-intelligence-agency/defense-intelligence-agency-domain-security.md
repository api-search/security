---
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "letsencrypt.org"
  - 128 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dia.mil
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar  3 14:07:57 2027 GMT
  host: www.dia.mil
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Defense Intelligence Agency Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Defense Intelligence Agency, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Defense Intelligence Agency
provider_slug: defense-intelligence-agency
slug: defense-intelligence-agency-domain-security
source_filename: defense-intelligence-agency-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dia.mil\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 14:07:57 2027 GMT\n  hsts: null\ndomains:\n- domain: dia.mil\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 128 issue \"letsencrypt.org\"\n  - 128 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/defense-intelligence-agency/security/defense-intelligence-agency-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Defense
- Department of Defense
- DIA
- Federal Government
- Intelligence
- Military Intelligence
- National Security
---

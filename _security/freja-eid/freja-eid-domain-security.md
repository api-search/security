---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:tac@frejaeid.se"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: frejaeid.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: frejaeid.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: org.frejaeid.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Freja eID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freja eID, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Freja eID
provider_slug: freja-eid
slug: freja-eid-domain-security
source_filename: freja-eid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: frejaeid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: false\n- host: org.frejaeid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: frejaeid.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:tac@frejaeid.se\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freja-eid/security/freja-eid-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Identity
- Authentication
- Digital Signature
- EU
- EEA
---

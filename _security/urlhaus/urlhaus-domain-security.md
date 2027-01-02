---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "swisssign.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "swisssign.com"
  - 0 issue "pki.goog"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: abuse.ch
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Mar 14 14:20:16 2027 GMT
  host: urlhaus-api.abuse.ch
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: URLhaus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for URLhaus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: URLhaus
provider_slug: urlhaus
slug: urlhaus-domain-security
source_filename: urlhaus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: urlhaus-api.abuse.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 14:20:16 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: abuse.ch\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"swisssign.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"swisssign.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/urlhaus/security/urlhaus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Anti Malware
- Public APIs
---

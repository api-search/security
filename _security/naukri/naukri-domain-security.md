---
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 issue "globalsign.com"
  - 0 iodef "mailto:jai.sharma@infoedge.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: naukri.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: naukri.com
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
name: Naukri Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Naukri, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Naukri
provider_slug: naukri
slug: naukri-domain-security
source_filename: naukri-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: naukri.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: naukri.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 iodef \"mailto:jai.sharma@infoedge.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/naukri/security/naukri-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Job
- Recruiting
- Careers
- India
---

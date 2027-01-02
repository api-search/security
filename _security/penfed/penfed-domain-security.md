---
description: ''
domains:
- bimi: true
  caa:
  - 128 iodef "mailto:appliedcryptography@penfed.org"
  - 0 issue "pki.goog"
  - 128 issue "digicert.com"
  - 128 issuewild ";"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: penfed.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: www.penfed.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PenFed Credit Union Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PenFed Credit Union, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PenFed Credit Union
provider_slug: penfed
slug: penfed-domain-security
source_filename: penfed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.penfed.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: penfed.org\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 128 iodef \"mailto:appliedcryptography@penfed.org\"\n  - 0 issue \"pki.goog\"\n  - 128 issue \"digicert.com\"\n  - 128 issuewild \";\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/penfed/security/penfed-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Financial Services
- Banking
- Credit Union
- United States
- Open Finance
---

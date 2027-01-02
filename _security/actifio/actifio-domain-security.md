---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog"
  - 0 iodef "mailto:netops@actifio.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: actifio.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 08:38:52 2027 GMT
  host: www.actifio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Actifio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Actifio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Actifio
provider_slug: actifio
slug: actifio-domain-security
source_filename: actifio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.actifio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:38:52 2027 GMT\n  hsts: false\ndomains:\n- domain: actifio.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog\"\n  - 0 iodef \"mailto:netops@actifio.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/actifio/security/actifio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data Management
- Backup
- Disaster Recovery
- Copy Data Management
- Business Continuity
- Cloud
- Enterprise Storage
---

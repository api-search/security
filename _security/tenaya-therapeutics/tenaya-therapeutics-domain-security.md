---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tenayatherapeutics.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - microsoft
hosts:
- cert_expires: Feb 25 23:31:37 2027 GMT
  host: www.tenayatherapeutics.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tenaya Therapeutics * Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tenaya Therapeutics *, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tenaya Therapeutics *
provider_slug: tenaya-therapeutics
slug: tenaya-therapeutics-domain-security
source_filename: tenaya-therapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tenayatherapeutics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:31:37 2027 GMT\n  hsts: false\ndomains:\n- domain: tenayatherapeutics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tenaya-therapeutics/security/tenaya-therapeutics-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Life Sciences
- Biotechnology
- Gene Therapy
- Cardiovascular
- Precision Medicine
- Clinical Stage
---

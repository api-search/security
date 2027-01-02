---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: celerion.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  7 17:30:44 2027 GMT
  host: www.celerion.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Celerion (H.I.G. Capital) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Celerion (H.I.G. Capital), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Celerion (H.I.G. Capital)
provider_slug: celerion-hig-capital
slug: celerion-hig-capital-domain-security
source_filename: celerion-hig-capital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.celerion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:30:44 2027 GMT\n  hsts: false\ndomains:\n- domain: celerion.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/celerion-hig-capital/security/celerion-hig-capital-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Healthcare
- Clinical Research
- Contract Research Organization
- Drug Development
- Bioanalytical Services
- Clinical Pharmacology
- Life Sciences
---

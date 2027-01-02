---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:pki@geomar.de"
  - 0 issuewild "pki.dfn.de"
  - 0 issue "sectigo.com"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: geomar.de
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - cisco
  - google
  - microsoft
  - miro
hosts:
- cert_expires: May 21 11:55:23 2027 GMT
  host: www.geomar.de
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
name: GEOMAR Helmholtz Centre for Ocean Research Kiel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GEOMAR Helmholtz Centre for Ocean Research Kiel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GEOMAR Helmholtz Centre for Ocean Research Kiel
provider_slug: geomar-helmholtz-centre-for-ocean-research-kiel
slug: geomar-helmholtz-centre-for-ocean-research-kiel-domain-security
source_filename: geomar-helmholtz-centre-for-ocean-research-kiel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.geomar.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 11:55:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: geomar.de\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:pki@geomar.de\"\n  - 0 issuewild \"pki.dfn.de\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - miro\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geomar-helmholtz-centre-for-ocean-research-kiel/security/geomar-helmholtz-centre-for-ocean-research-kiel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Research
- Oceanography
- Climate
- Marine Technology
---

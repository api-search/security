---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "globalsign.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: orsted.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - docusign
  - globalsign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jun 17 10:56:13 2027 GMT
  host: orsted.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Orsted Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orsted, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Orsted
provider_slug: orsted
slug: orsted-domain-security
source_filename: orsted-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orsted.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 17 10:56:13 2027 GMT\n  hsts: null\ndomains:\n- domain: orsted.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orsted/security/orsted-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Energy
- Renewables
- Offshore Wind
- Sustainability
- Denmark
- Company
---

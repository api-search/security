---
api_specs:
- filename: pactman-org-openapi.yml
  format: yaml
  label: Nonprofit Check Plus API
  slug: nonprofit-check-plus
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactman-org/openapi/pactman-org-openapi.yml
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
  domain: pactman.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 08:18:18 2027 GMT
  host: pactman.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pactman Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pactman, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Pactman
provider_slug: pactman-org
slug: pactman-org-domain-security
source_filename: pactman-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pactman.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:18:18 2027 GMT\n  hsts: false\ndomains:\n- domain: pactman.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pactman-org/security/pactman-org-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Non-Profit
- Verification
- Compliance
- Nonprofit Data
- IRS
- OFAC
- MCP
---

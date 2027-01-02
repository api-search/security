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
  domain: rithmcap.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: www.rithmcap.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: New Residential Investment Corp (Rithm Capital) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for New Residential Investment Corp (Rithm Capital), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: New Residential Investment Corp (Rithm Capital)
provider_slug: new-residential-investment
slug: new-residential-investment-domain-security
source_filename: new-residential-investment-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rithmcap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: rithmcap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/new-residential-investment/security/new-residential-investment-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Mortgage REIT
- Real Estate Investment Trust
- Asset Management
- Mortgage Origination
- Mortgage Servicing
- Alternative Investments
- Hedge Funds
- Private Credit
- Commercial Real Estate
- Single-Family Rental
- Financial Services
- Fortune 1000
---

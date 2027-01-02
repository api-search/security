---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dechert.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jan  4 23:59:59 2027 GMT
  host: www.dechert.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dechert Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dechert, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dechert
provider_slug: dechert
slug: dechert-domain-security
source_filename: dechert-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dechert.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: dechert.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dechert/security/dechert-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Antitrust
- Arbitration
- Artificial Intelligence
- Asset Management
- Banking
- CLOs
- Competitions
- Corporate
- Crisis Management
- Cryptocurrency
- Cybersecurity
- Privacy
- Employee Benefits
- Enforcement
- ESG
- Financial Restructuring
- Financial Services
- Fintech
- Global Finance
- Government Contracts
- Intellectual Property
- International Arbitration
- Investigations
- Investment Management
- Law
- Law Firms
- Legal
- Legal Services
- Life Sciences
- Litigation
- Mergers and Acquisitions
- National Security
- Permanent Capital
- Pharmaceuticals
- Private Client
- Private Credit
- Private Equity
- Product Liability
- Real Estate
- Regulatory
- Sovereign Wealth Funds
- Sustainability
- Tax
- White Collar
---

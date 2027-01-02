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
  domain: financialdata.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 21:06:50 2027 GMT
  host: financialdata.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FinancialData.Net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FinancialData.Net, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FinancialData.Net
provider_slug: financialdata-net
slug: financialdata-net-domain-security
source_filename: financialdata-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: financialdata.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:06:50 2027 GMT\n  hsts: null\ndomains:\n- domain: financialdata.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/financialdata-net/security/financialdata-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Financial Data
- Stock Market API
- Market Data
- Stocks
- ETFs
- Cryptocurrency
- Foreign Exchange
- Derivatives Options
- Fundamentals
- Insider Trading
- Institutional 13f
- ESG
- Economic Data
- MCP
- Investing
- Trading
---

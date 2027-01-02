---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digitrust.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@limitbreak.com"
  - 0 issue "amazon.com"
  - 0 issue "cloudflare.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: limitbreak.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 17:22:00 2027 GMT
  host: limitbreak.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Limit Break Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Limit Break, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: Limit Break
provider_slug: limit-break
slug: limit-break-domain-security
source_filename: limit-break-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: limitbreak.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 17:22:00 2027 GMT\n  hsts: null\ndomains:\n- domain: limitbreak.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digitrust.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@limitbreak.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"cloudflare.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/limit-break/security/limit-break-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Gaming
- Blockchain
- Smart Contracts
- Ethereum
- EVM
- Tokens
- NFT
- DeFi
- Creator Economy
- Solidity
- Agent Skills
---

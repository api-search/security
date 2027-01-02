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
  dnssec: true
  dnssec_validated: false
  domain: parallel.fi
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: rpc.parallel.fi
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Parallel Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parallel Finance, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Parallel Finance
provider_slug: parallel-finance
slug: parallel-finance-domain-security
source_filename: parallel-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rpc.parallel.fi\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: parallel.fi\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parallel-finance/security/parallel-finance-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- DeFi
- Blockchain
- Polkadot
- Lending
- Staking
- Money Market
- Substrate
- Web3
- Cryptocurrency
---

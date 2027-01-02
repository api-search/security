---
api_specs:
- filename: zetachain-query-api-openapi.yml
  format: yaml
  label: ZetaChain Query API
  slug: zetachain-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetachain/openapi/zetachain-query-api-openapi.yml
- filename: zetachain-service-api-openapi.yml
  format: yaml
  label: ZetaChain Service API
  slug: zetachain-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetachain/openapi/zetachain-service-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: zetachain.com
  spf: true
hosts:
- cert_expires: Jan 22 17:14:17 2027 GMT
  host: www.zetachain.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ZetaChain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZetaChain, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ZetaChain
provider_slug: zetachain
slug: zetachain-domain-security
source_filename: zetachain-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zetachain.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 17:14:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zetachain.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zetachain/security/zetachain-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Blockchain
- Cryptocurrency
- Web3
- Artificial Intelligence
- Privacy
- Solana
- RPC
---

---
api_specs:
- filename: tienda-crypto-openapi-generated.yml
  format: yaml
  label: TiendaCrypto API Broker (Doug)
  slug: tienda-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tienda-crypto/openapi/_ae-authored/tienda-crypto-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tiendacrypto.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jul  6 14:28:51 2027 GMT
  host: www.tiendacrypto.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TiendaCrypto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TiendaCrypto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TiendaCrypto
provider_slug: tienda-crypto
slug: tienda-crypto-domain-security
source_filename: tienda-crypto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tiendacrypto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  6 14:28:51 2027 GMT\n  hsts: false\ndomains:\n- domain: tiendacrypto.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tienda-crypto/security/tienda-crypto-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Brokerage
- Fintech
- Argentina
- Payments
- Blockchain
---

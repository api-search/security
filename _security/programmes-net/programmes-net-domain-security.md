---
api_specs:
- filename: programmes-net-converters-api-openapi.yml
  format: yaml
  label: programmes-net Converters API
  slug: programmes-net-converters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/programmes-net/openapi/programmes-net-converters-api-openapi.yml
- filename: programmes-net-cryptography-hashing-api-openapi.yml
  format: yaml
  label: programmes-net Cryptography & Hashing API
  slug: programmes-net-cryptography-hashing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/programmes-net/openapi/programmes-net-cryptography-hashing-api-openapi.yml
- filename: programmes-net-encoders-decoders-api-openapi.yml
  format: yaml
  label: programmes-net Encoders & Decoders API
  slug: programmes-net-encoders-decoders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/programmes-net/openapi/programmes-net-encoders-decoders-api-openapi.yml
- filename: programmes-net-formatters-validators-api-openapi.yml
  format: yaml
  label: programmes-net Formatters & Validators API
  slug: programmes-net-formatters-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/programmes-net/openapi/programmes-net-formatters-validators-api-openapi.yml
- filename: programmes-net-text-tools-api-openapi.yml
  format: yaml
  label: programmes-net Text Tools API
  slug: programmes-net-text-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/programmes-net/openapi/programmes-net-text-tools-api-openapi.yml
- filename: programmes-net-web-tools-api-openapi.yml
  format: yaml
  label: programmes-net Web Tools API
  slug: programmes-net-web-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/programmes-net/openapi/programmes-net-web-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: programmes.net
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 18:00:25 2027 GMT
  host: programmes.net
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: programmes-net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for programmes-net, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: programmes-net
provider_slug: programmes-net
slug: programmes-net-domain-security
source_filename: programmes-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: programmes.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:00:25 2027 GMT\n  hsts: null\ndomains:\n- domain: programmes.net\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/programmes-net/security/programmes-net-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Developer Tools
- OpenAPI
- MCP
---

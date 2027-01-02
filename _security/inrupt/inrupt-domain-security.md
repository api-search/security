---
api_specs:
- filename: inrupt-discovery-api-openapi.yml
  format: yaml
  label: Inrupt Discovery API
  slug: inrupt-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrupt/openapi/inrupt-discovery-api-openapi.yml
- filename: inrupt-jsonkeys-api-openapi.yml
  format: yaml
  label: Inrupt Jsonkeys API
  slug: inrupt-jsonkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrupt/openapi/inrupt-jsonkeys-api-openapi.yml
- filename: inrupt-subscription-api-openapi.yml
  format: yaml
  label: Inrupt Subscription API
  slug: inrupt-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inrupt/openapi/inrupt-subscription-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: inrupt.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Feb  9 12:24:41 2027 GMT
  host: www.inrupt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 09:44:02 2027 GMT
  host: docs.inrupt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 03:18:52 2027 GMT
  host: storage.inrupt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Inrupt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inrupt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Inrupt
provider_slug: inrupt
slug: inrupt-domain-security
source_filename: inrupt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inrupt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:24:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.inrupt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:44:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: storage.inrupt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 03:18:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: inrupt.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  -\
  \ 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inrupt/security/inrupt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Solid
- Personal Data Stores
- Decentralized Identity
- Privacy
- Access Control
- Verifiable Credentials
- Linked Data
- RDF
- Consent Management
- Data Wallets
- Agent Infrastructure
- MCP
- Enterprise Software
---

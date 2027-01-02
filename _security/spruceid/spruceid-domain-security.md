---
api_specs:
- filename: spruceid-credentials-api-openapi.yml
  format: yaml
  label: SpruceID Credentials API
  slug: spruceid-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spruceid/openapi/spruceid-credentials-api-openapi.yml
- filename: spruceid-health-api-openapi.yml
  format: yaml
  label: SpruceID Health API
  slug: spruceid-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spruceid/openapi/spruceid-health-api-openapi.yml
- filename: spruceid-identifiers-api-openapi.yml
  format: yaml
  label: SpruceID Identifiers API
  slug: spruceid-identifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spruceid/openapi/spruceid-identifiers-api-openapi.yml
- filename: spruceid-presentations-api-openapi.yml
  format: yaml
  label: SpruceID Presentations API
  slug: spruceid-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spruceid/openapi/spruceid-presentations-api-openapi.yml
- filename: spruceid-status-api-openapi.yml
  format: yaml
  label: SpruceID Status API
  slug: spruceid-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spruceid/openapi/spruceid-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spruceid.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ethereum.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - openai
hosts:
- cert_expires: Feb  8 15:01:37 2027 GMT
  host: spruceid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 10:21:48 2027 GMT
  host: eips.ethereum.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: oidc.spruceid.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SpruceID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpruceID, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SpruceID
provider_slug: spruceid
slug: spruceid-domain-security
source_filename: spruceid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spruceid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:01:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: eips.ethereum.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 10:21:48 2027 GMT\n  hsts: false\n- host: oidc.spruceid.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: spruceid.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ethereum.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n\
  \  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spruceid/security/spruceid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Decentralized Identity
- Verifiable Credentials
- DIDs
- Sign-In with Ethereum
- Identity Wallet
- Government
- OpenID Connect
- W3C Standards
---

---
api_specs:
- filename: proofdraw-account-api-openapi.yml
  format: yaml
  label: ProofDraw Account API
  slug: proofdraw-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofdraw/openapi/proofdraw-account-api-openapi.yml
- filename: proofdraw-auth-api-openapi.yml
  format: yaml
  label: ProofDraw Auth API
  slug: proofdraw-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofdraw/openapi/proofdraw-auth-api-openapi.yml
- filename: proofdraw-draws-api-openapi.yml
  format: yaml
  label: ProofDraw Draws API
  slug: proofdraw-draws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofdraw/openapi/proofdraw-draws-api-openapi.yml
- filename: proofdraw-system-api-openapi.yml
  format: yaml
  label: ProofDraw System API
  slug: proofdraw-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofdraw/openapi/proofdraw-system-api-openapi.yml
- filename: proofdraw-verification-api-openapi.yml
  format: yaml
  label: ProofDraw Verification API
  slug: proofdraw-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofdraw/openapi/proofdraw-verification-api-openapi.yml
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
  domain: proofdraw.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 00:34:48 2027 GMT
  host: proofdraw.com
  hsts: false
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
name: ProofDraw Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProofDraw, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ProofDraw
provider_slug: proofdraw
slug: proofdraw-domain-security
source_filename: proofdraw-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proofdraw.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 00:34:48 2027 GMT\n  hsts: false\ndomains:\n- domain: proofdraw.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proofdraw/security/proofdraw-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Randomness
- Provably Fair
- Drand
- Verifiable Randomness
- Cryptography
- raffle
- Giveaways
- Sweepstakes
- Lottery
- Verification
- Webhook
- REST API
---

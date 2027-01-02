---
api_specs:
- filename: sigstore-ca-api-openapi.yml
  format: yaml
  label: Sigstore CA API
  slug: sigstore-ca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigstore/openapi/sigstore-ca-api-openapi.yml
- filename: sigstore-entries-api-openapi.yml
  format: yaml
  label: Sigstore Entries API
  slug: sigstore-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigstore/openapi/sigstore-entries-api-openapi.yml
- filename: sigstore-index-api-openapi.yml
  format: yaml
  label: Sigstore Index API
  slug: sigstore-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigstore/openapi/sigstore-index-api-openapi.yml
- filename: sigstore-pubkey-api-openapi.yml
  format: yaml
  label: Sigstore Pubkey API
  slug: sigstore-pubkey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigstore/openapi/sigstore-pubkey-api-openapi.yml
- filename: sigstore-tlog-api-openapi.yml
  format: yaml
  label: Sigstore Tlog API
  slug: sigstore-tlog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigstore/openapi/sigstore-tlog-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@sigstore.dev"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sigstore.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 11:03:45 2027 GMT
  host: www.sigstore.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 10:53:41 2027 GMT
  host: docs.sigstore.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 15:00:26 2027 GMT
  host: rekor.sigstore.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sigstore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sigstore, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sigstore
provider_slug: sigstore
slug: sigstore-domain-security
source_filename: sigstore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sigstore.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:03:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sigstore.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:53:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rekor.sigstore.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:00:26 2027 GMT\n  hsts: false\ndomains:\n- domain: sigstore.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@sigstore.dev\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sigstore/security/sigstore-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Certificate Authority
- Code Signing
- Containers
- Cryptography
- Open Source
- PKI
- Security
- Software Supply Chain
- Transparency Log
---

---
api_specs:
- filename: crates-io-config-api-openapi.yml
  format: yaml
  label: crates.io Config API
  slug: crates-io-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crates-io/openapi/crates-io-config-api-openapi.yml
- filename: crates-io-crates-api-openapi.yml
  format: yaml
  label: crates.io Crates API
  slug: crates-io-crates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crates-io/openapi/crates-io-crates-api-openapi.yml
- filename: crates-io-index-api-openapi.yml
  format: yaml
  label: crates.io Index API
  slug: crates-io-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crates-io/openapi/crates-io-index-api-openapi.yml
- filename: crates-io-owners-api-openapi.yml
  format: yaml
  label: crates.io Owners API
  slug: crates-io-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crates-io/openapi/crates-io-owners-api-openapi.yml
- filename: crates-io-versions-api-openapi.yml
  format: yaml
  label: crates.io Versions API
  slug: crates-io-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crates-io/openapi/crates-io-versions-api-openapi.yml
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
  domain: crates.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rust-lang.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 15:26:58 2027 GMT
  host: crates.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: doc.rust-lang.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  8 13:16:24 2027 GMT
  host: index.crates.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: crates.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for crates.io, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: crates.io
provider_slug: crates-io
slug: crates-io-domain-security
source_filename: crates-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crates.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 15:26:58 2027 GMT\n  hsts: null\n- host: doc.rust-lang.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: false\n- host: index.crates.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 13:16:24 2027 GMT\n  hsts: false\ndomains:\n- domain: crates.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rust-lang.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crates-io/security/crates-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Rust
- Package Registry
- Crates
- Cargo
- Open Source
- Developer Tools
- Rust Foundation
---

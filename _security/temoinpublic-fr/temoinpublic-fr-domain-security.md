---
api_specs:
- filename: temoinpublic-fr-dater-api-openapi.yml
  format: yaml
  label: Témoin public Dater API
  slug: temoinpublic-fr-dater-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temoinpublic-fr/openapi/temoinpublic-fr-dater-api-openapi.yml
- filename: temoinpublic-fr-lire-api-openapi.yml
  format: yaml
  label: Témoin public Lire API
  slug: temoinpublic-fr-lire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temoinpublic-fr/openapi/temoinpublic-fr-lire-api-openapi.yml
- filename: temoinpublic-fr-registre-api-openapi.yml
  format: yaml
  label: Témoin public Registre API
  slug: temoinpublic-fr-registre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temoinpublic-fr/openapi/temoinpublic-fr-registre-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: temoinpublic.fr
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 18:24:59 2027 GMT
  host: temoinpublic.fr
  hsts: true
  hsts_max_age: 31536000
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
name: Témoin public Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Témoin public, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Témoin public
provider_slug: temoinpublic-fr
slug: temoinpublic-fr-domain-security
source_filename: temoinpublic-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: temoinpublic.fr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 18:24:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: temoinpublic.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/temoinpublic-fr/security/temoinpublic-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Public Records
- Timestamping
- Document Verification
- French Service
- Government
---

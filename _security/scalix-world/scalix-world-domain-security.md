---
api_specs:
- filename: scalix-world-openapi-generated.yml
  format: yaml
  label: Scalix World API
  slug: scalix-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalix-world/openapi/_ae-authored/scalix-world-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "letsencrypt.org; accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/3411852276"
  - 0 issue "letsencrypt.org; accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/3411852276"
  - 0 iodef "mailto:security@scalix.world"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: scalix.world
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 07:46:13 2027 GMT
  host: scalix.world
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 07:46:13 2027 GMT
  host: docs.scalix.world
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 07:46:13 2027 GMT
  host: api.scalix.world
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Scalix World Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scalix World, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Scalix World
provider_slug: scalix-world
slug: scalix-world-domain-security
source_filename: scalix-world-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scalix.world\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:46:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.scalix.world\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:46:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.scalix.world\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:46:13 2027 GMT\n  hsts: null\ndomains:\n- domain: scalix.world\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org; accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/3411852276\"\n  - 0 issue \"letsencrypt.org; accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/3411852276\"\n  - 0 iodef \"mailto:security@scalix.world\"\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scalix-world/security/scalix-world-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Cloud
- Platform
- Database
---

---
api_specs:
- filename: redirection-io-openapi-generated.yml
  format: yaml
  label: redirection.io API
  slug: redirection-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redirection-io/openapi/_ae-authored/redirection-io-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa:
  - 128 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: redirection.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 17 23:41:39 2027 GMT
  host: redirection.io
  hsts: true
  hsts_max_age: 3155760000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: redirection.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for redirection.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: redirection.io
provider_slug: redirection-io
slug: redirection-io-domain-security
source_filename: redirection-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: redirection.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:41:39 2027 GMT\n  hsts: true\n  hsts_max_age: 3155760000\ndomains:\n- domain: redirection.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 128 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/redirection-io/security/redirection-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- URL-Redirection
- SEO
- Developer
- API
- Service
---

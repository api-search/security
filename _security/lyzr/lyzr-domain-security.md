---
api_specs:
- filename: lyzr-openapi-generated.yml
  format: yaml
  label: Lyzr API
  slug: lyzr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lyzr/openapi/_ae-authored/lyzr-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - lyzr.tempurl.host.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: lyzr.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  6 20:15:14 2027 GMT
  host: lyzr.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lyzr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lyzr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Lyzr
provider_slug: lyzr
slug: lyzr-domain-security
source_filename: lyzr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lyzr.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 20:15:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lyzr.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - lyzr.tempurl.host.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lyzr/security/lyzr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Private Infrastructure
- Enterprise
- Governance
---

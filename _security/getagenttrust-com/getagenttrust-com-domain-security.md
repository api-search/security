---
api_specs:
- filename: getagenttrust-com-openapi-generated.yml
  format: yaml
  label: AgentTrust API
  slug: getagenttrust-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagenttrust-com/openapi/_ae-authored/getagenttrust-com-openapi-generated.yml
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
  domain: getagenttrust.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 08:45:33 2027 GMT
  host: getagenttrust.com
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
name: AgentTrust Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentTrust, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: AgentTrust
provider_slug: getagenttrust-com
slug: getagenttrust-com-domain-security
source_filename: getagenttrust-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getagenttrust.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 08:45:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getagenttrust.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getagenttrust-com/security/getagenttrust-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Trust
- Infrastructure
- Security
- Monitoring
- Company
---

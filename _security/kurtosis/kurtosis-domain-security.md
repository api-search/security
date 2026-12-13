---
api_specs:
- filename: kurtosis-openapi-generated.yml
  format: yaml
  label: Kurtosis API
  slug: kurtosis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurtosis/openapi/_ae-authored/kurtosis-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: kurtosis.com
  spf: true
hosts:
- cert_expires: Feb 28 02:08:00 2027 GMT
  host: www.kurtosis.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kurtosis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kurtosis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Kurtosis
provider_slug: kurtosis
slug: kurtosis-domain-security
source_filename: kurtosis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kurtosis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 02:08:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kurtosis.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kurtosis/security/kurtosis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Blockchain
- Open Source
- DevOps
- Infrastructure
- Platform
---

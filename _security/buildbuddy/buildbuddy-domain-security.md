---
api_specs:
- filename: buildbuddy-openapi-generated.yml
  format: yaml
  label: BuildBuddy API
  slug: buildbuddy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildbuddy/openapi/_ae-authored/buildbuddy-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: buildbuddy.io
  spf: true
hosts:
- cert_expires: Mar  7 20:45:02 2027 GMT
  host: buildbuddy.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BuildBuddy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BuildBuddy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BuildBuddy
provider_slug: buildbuddy
slug: buildbuddy-domain-security
source_filename: buildbuddy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buildbuddy.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:45:02 2027 GMT\n  hsts: false\ndomains:\n- domain: buildbuddy.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buildbuddy/security/buildbuddy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Builds
- CI/CD
- Bazel
- Remote Execution
- Cloud
---

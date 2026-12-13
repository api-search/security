---
api_specs:
- filename: artifact-engineer-openapi-generated.yml
  format: yaml
  label: Artifact API
  slug: artifact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifact-engineer/openapi/_ae-authored/artifact-engineer-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: artifact.engineer
  spf: true
hosts:
- cert_expires: Jan 27 04:25:03 2027 GMT
  host: www.artifact.engineer
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Artifact Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artifact, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Artifact
provider_slug: artifact-engineer
slug: artifact-engineer-domain-security
source_filename: artifact-engineer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.artifact.engineer\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 04:25:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: artifact.engineer\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/artifact-engineer/security/artifact-engineer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Electrical Design
- ECAD
- Hardware Engineering
- Wire Harness
- CAD
- Engineering Software
---

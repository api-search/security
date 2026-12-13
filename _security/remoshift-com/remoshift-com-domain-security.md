---
api_specs:
- filename: remoshift-com-gated-api-openapi.yml
  format: yaml
  label: RemoShift Gated API
  slug: remoshift-com-gated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoshift-com/openapi/remoshift-com-gated-api-openapi.yml
- filename: remoshift-com-open-api-openapi.yml
  format: yaml
  label: RemoShift Open API
  slug: remoshift-com-open-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoshift-com/openapi/remoshift-com-open-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: remoshift.com
  spf: true
hosts:
- cert_expires: Jan 12 19:50:47 2027 GMT
  host: remoshift.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RemoShift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RemoShift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RemoShift
provider_slug: remoshift-com
slug: remoshift-com-domain-security
source_filename: remoshift-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: remoshift.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 19:50:47 2027 GMT\n  hsts: false\ndomains:\n- domain: remoshift.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/remoshift-com/security/remoshift-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Remote Jobs
- Job Aggregator
- Open Data
- MCP
---

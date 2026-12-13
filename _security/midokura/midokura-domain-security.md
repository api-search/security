---
api_specs:
- filename: midokura-service-operator-openapi-generated.yml
  format: yaml
  label: Midokura service operator API
  slug: service-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midokura/openapi/_ae-authored/midokura-service-operator-openapi-generated.yml
- filename: midokura-v25.1.2-openapi-generated.yml
  format: yaml
  label: Midokura v25.1.2 API
  slug: v25.1.2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midokura/openapi/_ae-authored/midokura-v25.1.2-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: midokura.com
  spf: true
hosts:
- cert_expires: Jan  2 02:43:18 2027 GMT
  host: docs.midokura.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Midokura Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Midokura, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Midokura
provider_slug: midokura
slug: midokura-domain-security
source_filename: midokura-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.midokura.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 02:43:18 2027 GMT\n  hsts: false\ndomains:\n- domain: midokura.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/midokura/security/midokura-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- GPU
- Artificial Intelligence
- HPC
- Cloud
---

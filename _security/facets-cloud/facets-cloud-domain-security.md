---
api_specs:
- filename: facets-cloud-openapi-generated.yml
  format: yaml
  label: Facets.cloud API
  slug: facets-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facets-cloud/openapi/_ae-authored/facets-cloud-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: facets.cloud
  spf: true
hosts:
- cert_expires: Jan 22 20:27:33 2027 GMT
  host: www.facets.cloud
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Facets.cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Facets.cloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Facets.cloud
provider_slug: facets-cloud
slug: facets-cloud-domain-security
source_filename: facets-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.facets.cloud\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 20:27:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: facets.cloud\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/facets-cloud/security/facets-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Platform Engineering
- DevOps
- Automation
---

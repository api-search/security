---
api_specs:
- filename: fermyontechnologies-openapi.json
  format: json
  label: Fermyon Cloud API
  slug: fermyon-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyontechnologies/openapi/fermyontechnologies-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: fermyon.com
  spf: true
hosts:
- cert_expires: Jan 19 17:30:56 2027 GMT
  host: www.fermyon.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fermyon Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fermyon Technologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fermyon Technologies
provider_slug: fermyontechnologies
slug: fermyontechnologies-domain-security
source_filename: fermyontechnologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fermyon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 17:30:56 2027 GMT\n  hsts: null\ndomains:\n- domain: fermyon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fermyontechnologies/security/fermyontechnologies-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---

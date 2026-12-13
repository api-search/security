---
api_specs:
- filename: fleetdm-fleet-api-openapi.yml
  format: yaml
  label: Fleet Fleet API
  slug: fleetdm-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetdm/openapi/fleetdm-fleet-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: fleetdm.com
  spf: true
hosts:
- cert_expires: Jan 15 13:23:30 2027 GMT
  host: fleetdm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fleet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fleet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fleet
provider_slug: fleetdm
slug: fleetdm-domain-security
source_filename: fleetdm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fleetdm.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 13:23:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fleetdm.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fleetdm/security/fleetdm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Device Management
- Mobile Device Management
- Patch Management
- Vulnerability Management
- endpoint governance
- Cross-Platform
- Enterprise IT
---

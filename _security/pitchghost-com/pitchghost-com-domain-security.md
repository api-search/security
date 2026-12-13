---
api_specs:
- filename: pitchghost-com-actions-api-openapi.yml
  format: yaml
  label: PitchGhost Actions API
  slug: pitchghost-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-actions-api-openapi.yml
- filename: pitchghost-com-company-api-openapi.yml
  format: yaml
  label: PitchGhost Company API
  slug: pitchghost-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-company-api-openapi.yml
- filename: pitchghost-com-contacts-api-openapi.yml
  format: yaml
  label: PitchGhost Contacts API
  slug: pitchghost-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-contacts-api-openapi.yml
- filename: pitchghost-com-enrichment-api-openapi.yml
  format: yaml
  label: PitchGhost Enrichment API
  slug: pitchghost-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-enrichment-api-openapi.yml
- filename: pitchghost-com-finds-api-openapi.yml
  format: yaml
  label: PitchGhost Finds API
  slug: pitchghost-com-finds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-finds-api-openapi.yml
- filename: pitchghost-com-ghosts-api-openapi.yml
  format: yaml
  label: PitchGhost Ghosts API
  slug: pitchghost-com-ghosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-ghosts-api-openapi.yml
- filename: pitchghost-com-scans-api-openapi.yml
  format: yaml
  label: PitchGhost Scans API
  slug: pitchghost-com-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-scans-api-openapi.yml
- filename: pitchghost-com-system-api-openapi.yml
  format: yaml
  label: PitchGhost System API
  slug: pitchghost-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchghost-com/openapi/pitchghost-com-system-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: pitchghost.com
  spf: true
hosts:
- cert_expires: Feb 16 05:46:19 2027 GMT
  host: pitchghost.com
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PitchGhost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PitchGhost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PitchGhost
provider_slug: pitchghost-com
slug: pitchghost-com-domain-security
source_filename: pitchghost-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pitchghost.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:46:19 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: pitchghost.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pitchghost-com/security/pitchghost-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Social Listening
- Marketing
- Sales
- Communications
- Software-as-a-Service
---

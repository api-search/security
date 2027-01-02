---
api_specs:
- filename: upbound-control-planes-api-openapi.yml
  format: yaml
  label: Upbound Control Planes API
  slug: upbound-control-planes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upbound/openapi/upbound-control-planes-api-openapi.yml
- filename: upbound-organizations-api-openapi.yml
  format: yaml
  label: Upbound Organizations API
  slug: upbound-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upbound/openapi/upbound-organizations-api-openapi.yml
- filename: upbound-repositories-api-openapi.yml
  format: yaml
  label: Upbound Repositories API
  slug: upbound-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upbound/openapi/upbound-repositories-api-openapi.yml
- filename: upbound-robots-api-openapi.yml
  format: yaml
  label: Upbound Robots API
  slug: upbound-robots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upbound/openapi/upbound-robots-api-openapi.yml
- filename: upbound-teams-api-openapi.yml
  format: yaml
  label: Upbound Teams API
  slug: upbound-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upbound/openapi/upbound-teams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: upbound.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb 25 15:01:48 2027 GMT
  host: www.upbound.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 10:54:34 2027 GMT
  host: api.upbound.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Upbound Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upbound, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Upbound
provider_slug: upbound
slug: upbound-domain-security
source_filename: upbound-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.upbound.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 15:01:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.upbound.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 10:54:34 2027 GMT\n  hsts: null\ndomains:\n- domain: upbound.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upbound/security/upbound-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cloud Infrastructure
- Crossplane
- Developer Experience
- Internal Developer Platform
- Platform Engineering
---

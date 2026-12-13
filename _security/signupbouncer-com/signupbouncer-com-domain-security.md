---
api_specs:
- filename: signupbouncer-com-apps-api-openapi.yml
  format: yaml
  label: SignupBouncer Apps API
  slug: signupbouncer-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-apps-api-openapi.yml
- filename: signupbouncer-com-check-api-openapi.yml
  format: yaml
  label: SignupBouncer Check API
  slug: signupbouncer-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-check-api-openapi.yml
- filename: signupbouncer-com-confirm-api-openapi.yml
  format: yaml
  label: SignupBouncer Confirm API
  slug: signupbouncer-com-confirm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-confirm-api-openapi.yml
- filename: signupbouncer-com-hook-api-openapi.yml
  format: yaml
  label: SignupBouncer Hook API
  slug: signupbouncer-com-hook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-hook-api-openapi.yml
- filename: signupbouncer-com-hooks-api-openapi.yml
  format: yaml
  label: SignupBouncer Hooks API
  slug: signupbouncer-com-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-hooks-api-openapi.yml
- filename: signupbouncer-com-status-json-api-openapi.yml
  format: yaml
  label: SignupBouncer Status.json API
  slug: signupbouncer-com-status-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signupbouncer-com/openapi/signupbouncer-com-status-json-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: signupbouncer.com
  spf: true
hosts:
- cert_expires: Jan 12 01:23:03 2027 GMT
  host: signupbouncer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SignupBouncer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SignupBouncer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SignupBouncer
provider_slug: signupbouncer-com
slug: signupbouncer-com-domain-security
source_filename: signupbouncer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signupbouncer.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 01:23:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: signupbouncer.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signupbouncer-com/security/signupbouncer-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---

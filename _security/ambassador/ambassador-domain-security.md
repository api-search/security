---
api_specs:
- filename: ambassador-diagnostics-api-openapi.yml
  format: yaml
  label: Ambassador Diagnostics API
  slug: ambassador-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambassador/openapi/ambassador-diagnostics-api-openapi.yml
- filename: ambassador-hosts-api-openapi.yml
  format: yaml
  label: Ambassador Hosts API
  slug: ambassador-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambassador/openapi/ambassador-hosts-api-openapi.yml
- filename: ambassador-mappings-api-openapi.yml
  format: yaml
  label: Ambassador Mappings API
  slug: ambassador-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambassador/openapi/ambassador-mappings-api-openapi.yml
- filename: ambassador-modules-api-openapi.yml
  format: yaml
  label: Ambassador Modules API
  slug: ambassador-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambassador/openapi/ambassador-modules-api-openapi.yml
- filename: ambassador-tlscontexts-api-openapi.yml
  format: yaml
  label: Ambassador TLSContexts API
  slug: ambassador-tlscontexts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambassador/openapi/ambassador-tlscontexts-api-openapi.yml
- filename: ambassador-rate-limits-api-openapi.yml
  format: yaml
  label: Ambassador Rate Limits API
  slug: ambassador-rate-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambassador/openapi/ambassador-rate-limits-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getambassador.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 05:45:09 2027 GMT
  host: www.getambassador.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ambassador Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ambassador, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ambassador
provider_slug: ambassador
slug: ambassador-domain-security
source_filename: ambassador-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getambassador.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 05:45:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getambassador.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ambassador/security/ambassador-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Development
- Gateways
- Ingress
- Kubernetes
- Mock Servers
- Mock
- Platform
- Testing
- API Gateway
---

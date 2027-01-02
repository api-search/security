---
api_specs:
- filename: emissary-ingress-host-api-openapi.yml
  format: yaml
  label: Emissary-Ingress Host API
  slug: emissary-ingress-host-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emissary-ingress/openapi/emissary-ingress-host-api-openapi.yml
- filename: emissary-ingress-mapping-api-openapi.yml
  format: yaml
  label: Emissary-Ingress Mapping API
  slug: emissary-ingress-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emissary-ingress/openapi/emissary-ingress-mapping-api-openapi.yml
- filename: emissary-ingress-ratelimitservice-api-openapi.yml
  format: yaml
  label: Emissary-Ingress RateLimitService API
  slug: emissary-ingress-ratelimitservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emissary-ingress/openapi/emissary-ingress-ratelimitservice-api-openapi.yml
- filename: emissary-ingress-tlscontext-api-openapi.yml
  format: yaml
  label: Emissary-Ingress TLSContext API
  slug: emissary-ingress-tlscontext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emissary-ingress/openapi/emissary-ingress-tlscontext-api-openapi.yml
- filename: emissary-ingress-auth-service-api-openapi.yml
  format: yaml
  label: Emissary-Ingress Auth Service API
  slug: emissary-ingress-auth-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emissary-ingress/openapi/emissary-ingress-auth-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: emissary-ingress.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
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
- cert_expires: Mar  1 15:44:44 2027 GMT
  host: emissary-ingress.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Emissary-Ingress Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emissary-Ingress, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Emissary-Ingress
provider_slug: emissary-ingress
slug: emissary-ingress-domain-security
source_filename: emissary-ingress-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emissary-ingress.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:44:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.getambassador.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 05:45:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: emissary-ingress.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getambassador.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emissary-ingress/security/emissary-ingress-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Gateway
- Cloud-Native
- Envoy
- Incubating
- Ingress
- Kubernetes
---

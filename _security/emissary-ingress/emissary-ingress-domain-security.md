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
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: getambassador.io
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: emissary-ingress.dev
  spf: false
hosts:
- cert_expires: Jan 10 05:14:36 2027 GMT
  host: www.getambassador.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  1 15:44:44 2027 GMT
  host: emissary-ingress.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Emissary-Ingress Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emissary-Ingress, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Emissary-Ingress
provider_slug: emissary-ingress
slug: emissary-ingress-domain-security
source_filename: emissary-ingress-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getambassador.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 05:14:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: emissary-ingress.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:44:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getambassador.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: emissary-ingress.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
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

---
api_specs:
- filename: crossplane-compositeresourcedefinitions-api-openapi.yml
  format: yaml
  label: Crossplane CompositeResourceDefinitions API
  slug: crossplane-compositeresourcedefinitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossplane/openapi/crossplane-compositeresourcedefinitions-api-openapi.yml
- filename: crossplane-compositions-api-openapi.yml
  format: yaml
  label: Crossplane Compositions API
  slug: crossplane-compositions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossplane/openapi/crossplane-compositions-api-openapi.yml
- filename: crossplane-configurations-api-openapi.yml
  format: yaml
  label: Crossplane Configurations API
  slug: crossplane-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossplane/openapi/crossplane-configurations-api-openapi.yml
- filename: crossplane-deploymentruntimeconfigs-api-openapi.yml
  format: yaml
  label: Crossplane DeploymentRuntimeConfigs API
  slug: crossplane-deploymentruntimeconfigs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossplane/openapi/crossplane-deploymentruntimeconfigs-api-openapi.yml
- filename: crossplane-environmentconfigs-api-openapi.yml
  format: yaml
  label: Crossplane EnvironmentConfigs API
  slug: crossplane-environmentconfigs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossplane/openapi/crossplane-environmentconfigs-api-openapi.yml
- filename: crossplane-functions-api-openapi.yml
  format: yaml
  label: Crossplane Functions API
  slug: crossplane-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossplane/openapi/crossplane-functions-api-openapi.yml
- filename: crossplane-providers-api-openapi.yml
  format: yaml
  label: Crossplane Providers API
  slug: crossplane-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossplane/openapi/crossplane-providers-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: crossplane.io
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: default.svc
  spf: false
hosts:
- cert_expires: Jan  8 21:24:07 2027 GMT
  host: www.crossplane.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  8 21:24:07 2027 GMT
  host: docs.crossplane.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- host: kubernetes.default.svc
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Crossplane Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crossplane, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crossplane
provider_slug: crossplane
slug: crossplane-domain-security
source_filename: crossplane-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crossplane.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 21:24:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.crossplane.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 21:24:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: kubernetes.default.svc\n  https: false\ndomains:\n- domain: crossplane.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: default.svc\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crossplane/security/crossplane-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache 2.0
- CNCF
- Cloud-Native
- COMPOSITION
- Control Plane
- Custom Resource Definitions
- Graduated
- Infrastructure as Code
- Kubernetes
- Multi-Cloud
- Open Source
- Platform Engineering
- Providers
---

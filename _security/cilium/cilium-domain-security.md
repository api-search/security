---
api_specs:
- filename: cilium-hubble-asyncapi.yml
  format: yaml
  label: Hubble API
  slug: hubble-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/cilium/asyncapi/cilium-hubble-asyncapi.yml
- filename: cilium-bgp-api-openapi.yml
  format: yaml
  label: Cilium BGP API
  slug: cilium-bgp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cilium/openapi/cilium-bgp-api-openapi.yml
- filename: cilium-daemon-api-openapi.yml
  format: yaml
  label: Cilium Daemon API
  slug: cilium-daemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cilium/openapi/cilium-daemon-api-openapi.yml
- filename: cilium-endpoint-api-openapi.yml
  format: yaml
  label: Cilium Endpoint API
  slug: cilium-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cilium/openapi/cilium-endpoint-api-openapi.yml
- filename: cilium-ipam-api-openapi.yml
  format: yaml
  label: Cilium IPAM API
  slug: cilium-ipam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cilium/openapi/cilium-ipam-api-openapi.yml
- filename: cilium-lrp-api-openapi.yml
  format: yaml
  label: Cilium Lrp API
  slug: cilium-lrp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cilium/openapi/cilium-lrp-api-openapi.yml
- filename: cilium-policy-api-openapi.yml
  format: yaml
  label: Cilium Policy API
  slug: cilium-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cilium/openapi/cilium-policy-api-openapi.yml
- filename: cilium-prefilter-api-openapi.yml
  format: yaml
  label: Cilium Prefilter API
  slug: cilium-prefilter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cilium/openapi/cilium-prefilter-api-openapi.yml
- filename: cilium-service-api-openapi.yml
  format: yaml
  label: Cilium Service API
  slug: cilium-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cilium/openapi/cilium-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cilium.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tetragon.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 17:03:59 2027 GMT
  host: cilium.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 22:36:07 2027 GMT
  host: docs.cilium.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 29 00:45:55 2027 GMT
  host: tetragon.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cilium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cilium, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cilium
provider_slug: cilium
slug: cilium-domain-security
source_filename: cilium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cilium.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 17:03:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cilium.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:36:07 2027 GMT\n  hsts: false\n- host: tetragon.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 00:45:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: cilium.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: tetragon.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cilium/security/cilium-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud-Native
- eBPF
- Kubernetes
- Networking
- Security
---

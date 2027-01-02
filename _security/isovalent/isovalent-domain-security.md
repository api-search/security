---
api_specs:
- filename: isovalent-bgp-api-openapi.yml
  format: yaml
  label: Isovalent Bgp API
  slug: isovalent-bgp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isovalent/openapi/isovalent-bgp-api-openapi.yml
- filename: isovalent-connectivity-api-openapi.yml
  format: yaml
  label: Isovalent Connectivity API
  slug: isovalent-connectivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isovalent/openapi/isovalent-connectivity-api-openapi.yml
- filename: isovalent-daemon-api-openapi.yml
  format: yaml
  label: Isovalent Daemon API
  slug: isovalent-daemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isovalent/openapi/isovalent-daemon-api-openapi.yml
- filename: isovalent-endpoint-api-openapi.yml
  format: yaml
  label: Isovalent Endpoint API
  slug: isovalent-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isovalent/openapi/isovalent-endpoint-api-openapi.yml
- filename: isovalent-healthz-api-openapi.yml
  format: yaml
  label: Isovalent Healthz API
  slug: isovalent-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isovalent/openapi/isovalent-healthz-api-openapi.yml
- filename: isovalent-ipam-api-openapi.yml
  format: yaml
  label: Isovalent Ipam API
  slug: isovalent-ipam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isovalent/openapi/isovalent-ipam-api-openapi.yml
- filename: isovalent-policy-api-openapi.yml
  format: yaml
  label: Isovalent Policy API
  slug: isovalent-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isovalent/openapi/isovalent-policy-api-openapi.yml
- filename: isovalent-prefilter-api-openapi.yml
  format: yaml
  label: Isovalent Prefilter API
  slug: isovalent-prefilter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isovalent/openapi/isovalent-prefilter-api-openapi.yml
- filename: isovalent-service-api-openapi.yml
  format: yaml
  label: Isovalent Service API
  slug: isovalent-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isovalent/openapi/isovalent-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "identrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: isovalent.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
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
hosts:
- cert_expires: Mar 16 06:13:46 2027 GMT
  host: isovalent.com
  hsts: true
  hsts_max_age: 63072000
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
- host: hubble-relay.kube-system.svc.cluster.local
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Isovalent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Isovalent, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Isovalent
provider_slug: isovalent
slug: isovalent-domain-security
source_filename: isovalent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: isovalent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 06:13:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.cilium.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:36:07 2027 GMT\n  hsts: false\n- host: hubble-relay.kube-system.svc.cluster.local\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: isovalent.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"identrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cilium.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/isovalent/security/isovalent-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Networking
- Kubernetes
- eBPF
- Security
- Observability
- Cloud-Native
- Service Mesh
- CNI
- Container Networking
---

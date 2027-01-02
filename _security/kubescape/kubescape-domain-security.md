---
api_specs:
- filename: kubescape-access-keys-api-openapi.yml
  format: yaml
  label: Kubescape Access Keys API
  slug: kubescape-access-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubescape/openapi/kubescape-access-keys-api-openapi.yml
- filename: kubescape-network-policies-api-openapi.yml
  format: yaml
  label: Kubescape Network Policies API
  slug: kubescape-network-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubescape/openapi/kubescape-network-policies-api-openapi.yml
- filename: kubescape-posture-compliance-api-openapi.yml
  format: yaml
  label: Kubescape Posture & Compliance API
  slug: kubescape-posture-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubescape/openapi/kubescape-posture-compliance-api-openapi.yml
- filename: kubescape-registry-repository-api-openapi.yml
  format: yaml
  label: Kubescape Registry & Repository API
  slug: kubescape-registry-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubescape/openapi/kubescape-registry-repository-api-openapi.yml
- filename: kubescape-runtime-security-api-openapi.yml
  format: yaml
  label: Kubescape Runtime Security API
  slug: kubescape-runtime-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubescape/openapi/kubescape-runtime-security-api-openapi.yml
- filename: kubescape-vulnerabilities-api-openapi.yml
  format: yaml
  label: Kubescape Vulnerabilities API
  slug: kubescape-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubescape/openapi/kubescape-vulnerabilities-api-openapi.yml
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
  domain: kubescape.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: armosec.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 17 08:18:47 2027 GMT
  host: kubescape.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 19:55:02 2027 GMT
  host: www.armosec.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 16:38:13 2027 GMT
  host: hub.armosec.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kubescape Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kubescape, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Kubescape
provider_slug: kubescape
slug: kubescape-domain-security
source_filename: kubescape-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kubescape.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:18:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.armosec.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:55:02 2027 GMT\n  hsts: false\n- host: hub.armosec.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 16:38:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kubescape.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: armosec.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kubescape/security/kubescape-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Kubernetes Security
- Cloud Native Security
- Container Security
- DevSecOps
- Kubernetes
- Vulnerability Scanning
- Compliance
- Runtime Security
- CNCF
- Open Source
---

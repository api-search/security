---
api_specs:
- filename: kyverno-clusterpolicyreports-api-openapi.yml
  format: yaml
  label: Kyverno ClusterPolicyReports API
  slug: kyverno-clusterpolicyreports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyverno/openapi/kyverno-clusterpolicyreports-api-openapi.yml
- filename: kyverno-health-api-openapi.yml
  format: yaml
  label: Kyverno Health API
  slug: kyverno-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyverno/openapi/kyverno-health-api-openapi.yml
- filename: kyverno-namespaces-api-openapi.yml
  format: yaml
  label: Kyverno Namespaces API
  slug: kyverno-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyverno/openapi/kyverno-namespaces-api-openapi.yml
- filename: kyverno-policies-api-openapi.yml
  format: yaml
  label: Kyverno Policies API
  slug: kyverno-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyverno/openapi/kyverno-policies-api-openapi.yml
- filename: kyverno-results-api-openapi.yml
  format: yaml
  label: Kyverno Results API
  slug: kyverno-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyverno/openapi/kyverno-results-api-openapi.yml
- filename: kyverno-sources-api-openapi.yml
  format: yaml
  label: Kyverno Sources API
  slug: kyverno-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyverno/openapi/kyverno-sources-api-openapi.yml
- filename: kyverno-policy-reports-api-openapi.yml
  format: yaml
  label: Kyverno Policy Reports API
  slug: kyverno-policy-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kyverno/openapi/kyverno-policy-reports-api-openapi.yml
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
  domain: kyverno.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 06:16:25 2027 GMT
  host: kyverno.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kyverno Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kyverno, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Kyverno
provider_slug: kyverno
slug: kyverno-domain-security
source_filename: kyverno-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kyverno.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 06:16:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kyverno.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kyverno/security/kyverno-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud-Native
- Governance
- Kubernetes
- Policy Management
- Security
---

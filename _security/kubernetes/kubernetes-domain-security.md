---
api_specs:
- filename: kubernetes-autoscaling-api-openapi.yml
  format: yaml
  label: Kubernetes Autoscaling API
  slug: kubernetes-autoscaling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-autoscaling-api-openapi.yml
- filename: kubernetes-cluster-api-openapi.yml
  format: yaml
  label: Kubernetes Cluster API
  slug: kubernetes-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-cluster-api-openapi.yml
- filename: kubernetes-config-api-openapi.yml
  format: yaml
  label: Kubernetes Config API
  slug: kubernetes-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-config-api-openapi.yml
- filename: kubernetes-events-api-openapi.yml
  format: yaml
  label: Kubernetes Events API
  slug: kubernetes-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-events-api-openapi.yml
- filename: kubernetes-namespaces-api-openapi.yml
  format: yaml
  label: Kubernetes Namespaces API
  slug: kubernetes-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-namespaces-api-openapi.yml
- filename: kubernetes-rbac-api-openapi.yml
  format: yaml
  label: Kubernetes RBAC API
  slug: kubernetes-rbac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-rbac-api-openapi.yml
- filename: kubernetes-workloads-api-openapi.yml
  format: yaml
  label: Kubernetes Workloads API
  slug: kubernetes-workloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-workloads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kubernetes.io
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
  domain: default.svc
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 10 13:33:50 2027 GMT
  host: kubernetes.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: kubernetes.default.svc
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kubernetes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kubernetes, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Kubernetes
provider_slug: kubernetes
slug: kubernetes-domain-security
source_filename: kubernetes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kubernetes.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 13:33:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: kubernetes.default.svc\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: kubernetes.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: default.svc\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kubernetes/security/kubernetes-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Automation
- Cloud-Native
- CNCF
- Containers
- Deployment
- Open Source
- Scaling
- Container Orchestration
---

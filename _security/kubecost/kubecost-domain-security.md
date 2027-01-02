---
api_specs:
- filename: kubecost-model-api-openapi.yml
  format: yaml
  label: Kubecost Model API
  slug: kubecost-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubecost/openapi/kubecost-model-api-openapi.yml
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
  domain: kubecost.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  2 14:21:50 2027 GMT
  host: kubecost.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 09:51:50 2027 GMT
  host: docs.kubecost.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kubecost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kubecost, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kubecost
provider_slug: kubecost
slug: kubecost-domain-security
source_filename: kubecost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kubecost.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 14:21:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.kubecost.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 09:51:50 2027 GMT\n  hsts: null\ndomains:\n- domain: kubecost.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kubecost/security/kubecost-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Cost
- Cost Monitoring
- Kubernetes
- Optimization
- Spending
---

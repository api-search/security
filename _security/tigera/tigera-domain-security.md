---
api_specs:
- filename: tigera-projectcalicoorg-api-openapi.yml
  format: yaml
  label: Tigera Projectcalico Org API
  slug: tigera-projectcalicoorg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tigera/openapi/tigera-projectcalicoorg-api-openapi.yml
- filename: tigera-projectcalicoorg-v3-api-openapi.yml
  format: yaml
  label: Tigera Projectcalico Org V3 API
  slug: tigera-projectcalicoorg-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tigera/openapi/tigera-projectcalicoorg-v3-api-openapi.yml
- filename: tigera-version-api-openapi.yml
  format: yaml
  label: Tigera Version API
  slug: tigera-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tigera/openapi/tigera-version-api-openapi.yml
- filename: tigera-apis-api-openapi.yml
  format: yaml
  label: Tigera APIS API
  slug: tigera-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tigera/openapi/tigera-apis-api-openapi.yml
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
  domain: tigera.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: calico-system.svc
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 04:44:17 2027 GMT
  host: www.tigera.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: goldmane.calico-system.svc
  https: false
  https_record:
    present: false
- cert_expires: Jan 22 16:03:41 2027 GMT
  host: docs.tigera.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tigera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tigera, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tigera
provider_slug: tigera
slug: tigera-domain-security
source_filename: tigera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tigera.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:44:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: goldmane.calico-system.svc\n  https_record:\n    present: false\n  https: false\n- host: docs.tigera.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 16:03:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tigera.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: calico-system.svc\n\
  \  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tigera/security/tigera-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Kubernetes
- Networking
- Network Security
- Container Security
- Cloud-Native
- Observability
- Microsegmentation
- Zero Trust
- eBPF
- Open Source
---

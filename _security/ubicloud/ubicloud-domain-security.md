---
api_specs:
- filename: ubicloud-audit-log-api-openapi.yml
  format: yaml
  label: Ubicloud Audit Log API
  slug: ubicloud-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-audit-log-api-openapi.yml
- filename: ubicloud-firewall-api-openapi.yml
  format: yaml
  label: Ubicloud Firewall API
  slug: ubicloud-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-firewall-api-openapi.yml
- filename: ubicloud-firewall-rule-api-openapi.yml
  format: yaml
  label: Ubicloud Firewall Rule API
  slug: ubicloud-firewall-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-firewall-rule-api-openapi.yml
- filename: ubicloud-github-api-openapi.yml
  format: yaml
  label: Ubicloud GitHub API
  slug: ubicloud-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-github-api-openapi.yml
- filename: ubicloud-inference-api-key-api-openapi.yml
  format: yaml
  label: Ubicloud Inference Api Key API
  slug: ubicloud-inference-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-inference-api-key-api-openapi.yml
- filename: ubicloud-inference-endpoint-api-openapi.yml
  format: yaml
  label: Ubicloud Inference Endpoint API
  slug: ubicloud-inference-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-inference-endpoint-api-openapi.yml
- filename: ubicloud-kubernetes-cluster-api-openapi.yml
  format: yaml
  label: Ubicloud Kubernetes Cluster API
  slug: ubicloud-kubernetes-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-kubernetes-cluster-api-openapi.yml
- filename: ubicloud-load-balancer-api-openapi.yml
  format: yaml
  label: Ubicloud Load Balancer API
  slug: ubicloud-load-balancer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-load-balancer-api-openapi.yml
- filename: ubicloud-machine-image-api-openapi.yml
  format: yaml
  label: Ubicloud Machine Image API
  slug: ubicloud-machine-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-machine-image-api-openapi.yml
- filename: ubicloud-postgres-database-api-openapi.yml
  format: yaml
  label: Ubicloud Postgres Database API
  slug: ubicloud-postgres-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-postgres-database-api-openapi.yml
- filename: ubicloud-postgres-firewall-rule-api-openapi.yml
  format: yaml
  label: Ubicloud Postgres Firewall Rule API
  slug: ubicloud-postgres-firewall-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-postgres-firewall-rule-api-openapi.yml
- filename: ubicloud-postgres-log-destination-api-openapi.yml
  format: yaml
  label: Ubicloud Postgres Log Destination API
  slug: ubicloud-postgres-log-destination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-postgres-log-destination-api-openapi.yml
- filename: ubicloud-postgres-metric-destination-api-openapi.yml
  format: yaml
  label: Ubicloud Postgres Metric Destination API
  slug: ubicloud-postgres-metric-destination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-postgres-metric-destination-api-openapi.yml
- filename: ubicloud-private-location-api-openapi.yml
  format: yaml
  label: Ubicloud Private Location API
  slug: ubicloud-private-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-private-location-api-openapi.yml
- filename: ubicloud-private-subnet-api-openapi.yml
  format: yaml
  label: Ubicloud Private Subnet API
  slug: ubicloud-private-subnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-private-subnet-api-openapi.yml
- filename: ubicloud-project-api-openapi.yml
  format: yaml
  label: Ubicloud Project API
  slug: ubicloud-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-project-api-openapi.yml
- filename: ubicloud-ssh-public-key-api-openapi.yml
  format: yaml
  label: Ubicloud SSH Public Key API
  slug: ubicloud-ssh-public-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-ssh-public-key-api-openapi.yml
- filename: ubicloud-virtual-machine-api-openapi.yml
  format: yaml
  label: Ubicloud Virtual Machine API
  slug: ubicloud-virtual-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubicloud/openapi/ubicloud-virtual-machine-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ubicloud.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb  4 07:41:54 2027 GMT
  host: www.ubicloud.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 02:42:02 2027 GMT
  host: api.ubicloud.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ubicloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ubicloud, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ubicloud
provider_slug: ubicloud
slug: ubicloud-domain-security
source_filename: ubicloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ubicloud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 07:41:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ubicloud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 02:42:02 2027 GMT\n  hsts: null\ndomains:\n- domain: ubicloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ubicloud/security/ubicloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud Computing
- Open Source
- Infrastructure-as-a-Service
- PostgreSQL
- Kubernetes
- Virtual Machines
- GitHub Actions
---

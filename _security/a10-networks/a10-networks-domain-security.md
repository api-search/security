---
api_specs:
- filename: a10-networks-authentication-api-openapi.yml
  format: yaml
  label: A10 Networks Authentication API
  slug: a10-networks-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-authentication-api-openapi.yml
- filename: a10-networks-slb-health-monitor-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Health Monitor API
  slug: a10-networks-slb-health-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-health-monitor-api-openapi.yml
- filename: a10-networks-slb-server-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Server API
  slug: a10-networks-slb-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-server-api-openapi.yml
- filename: a10-networks-slb-service-group-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Service Group API
  slug: a10-networks-slb-service-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-service-group-api-openapi.yml
- filename: a10-networks-slb-virtual-server-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Virtual Server API
  slug: a10-networks-slb-virtual-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-virtual-server-api-openapi.yml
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
  domain: a10networks.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - microsoft
  - openai
hosts:
- cert_expires: Feb  4 00:12:27 2027 GMT
  host: www.a10networks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 05:52:51 2027 GMT
  host: documentation.a10networks.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: A10 Networks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for A10 Networks, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: A10 Networks
provider_slug: a10-networks
slug: a10-networks-domain-security
source_filename: a10-networks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.a10networks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 00:12:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: documentation.a10networks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 05:52:51 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: a10networks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a10-networks/security/a10-networks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Application Delivery
- Load Balancing
- DDoS Protection
- Application Delivery Controller
- Network Security
- Web Application Firewall
- SSL Decryption
- CGNAT
- Cybersecurity
- Infrastructure
- Kubernetes
- Terraform
- Ansible
- REST API
- Networking
---

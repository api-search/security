---
api_specs:
- filename: proxmox-access-api-openapi.yml
  format: yaml
  label: Proxmox VE Access API
  slug: proxmox-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmox/openapi/proxmox-access-api-openapi.yml
- filename: proxmox-cluster-api-openapi.yml
  format: yaml
  label: Proxmox VE Cluster API
  slug: proxmox-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmox/openapi/proxmox-cluster-api-openapi.yml
- filename: proxmox-containers-api-openapi.yml
  format: yaml
  label: Proxmox VE Containers API
  slug: proxmox-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmox/openapi/proxmox-containers-api-openapi.yml
- filename: proxmox-nodes-api-openapi.yml
  format: yaml
  label: Proxmox VE Nodes API
  slug: proxmox-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmox/openapi/proxmox-nodes-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: proxmox.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: your.server
  spf: false
hosts:
- cert_expires: Jan 24 23:18:11 2027 GMT
  host: www.proxmox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 21 21:12:47 2027 GMT
  host: pve.proxmox.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: your.server
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Proxmox VE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proxmox VE, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Proxmox VE
provider_slug: proxmox
slug: proxmox-domain-security
source_filename: proxmox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.proxmox.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 23:18:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pve.proxmox.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 21:12:47 2027 GMT\n  hsts: false\n- host: your.server\n  https: false\ndomains:\n- domain: proxmox.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: your.server\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proxmox/security/proxmox-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Virtualization
- KVM
- Containers
- LXC
- Clustering
- Open Source
---

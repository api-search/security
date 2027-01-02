---
api_specs:
- filename: podman-artifacts-api-openapi.yml
  format: yaml
  label: Podman Artifacts API
  slug: podman-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-artifacts-api-openapi.yml
- filename: podman-containers-api-openapi.yml
  format: yaml
  label: Podman Containers API
  slug: podman-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-containers-api-openapi.yml
- filename: podman-containers-compat-api-openapi.yml
  format: yaml
  label: Podman containers (compat) API
  slug: podman-containers-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-containers-compat-api-openapi.yml
- filename: podman-exec-api-openapi.yml
  format: yaml
  label: Podman Exec API
  slug: podman-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-exec-api-openapi.yml
- filename: podman-exec-compat-api-openapi.yml
  format: yaml
  label: Podman exec (compat) API
  slug: podman-exec-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-exec-compat-api-openapi.yml
- filename: podman-images-api-openapi.yml
  format: yaml
  label: Podman Images API
  slug: podman-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-images-api-openapi.yml
- filename: podman-images-compat-api-openapi.yml
  format: yaml
  label: Podman images (compat) API
  slug: podman-images-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-images-compat-api-openapi.yml
- filename: podman-manifests-api-openapi.yml
  format: yaml
  label: Podman Manifests API
  slug: podman-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-manifests-api-openapi.yml
- filename: podman-networks-api-openapi.yml
  format: yaml
  label: Podman Networks API
  slug: podman-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-networks-api-openapi.yml
- filename: podman-networks-compat-api-openapi.yml
  format: yaml
  label: Podman networks (compat) API
  slug: podman-networks-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-networks-compat-api-openapi.yml
- filename: podman-pods-api-openapi.yml
  format: yaml
  label: Podman Pods API
  slug: podman-pods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-pods-api-openapi.yml
- filename: podman-quadlets-api-openapi.yml
  format: yaml
  label: Podman Quadlets API
  slug: podman-quadlets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-quadlets-api-openapi.yml
- filename: podman-secrets-api-openapi.yml
  format: yaml
  label: Podman Secrets API
  slug: podman-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-secrets-api-openapi.yml
- filename: podman-secrets-compat-api-openapi.yml
  format: yaml
  label: Podman secrets (compat) API
  slug: podman-secrets-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-secrets-compat-api-openapi.yml
- filename: podman-system-api-openapi.yml
  format: yaml
  label: Podman System API
  slug: podman-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-system-api-openapi.yml
- filename: podman-system-compat-api-openapi.yml
  format: yaml
  label: Podman system (compat) API
  slug: podman-system-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-system-compat-api-openapi.yml
- filename: podman-volumes-api-openapi.yml
  format: yaml
  label: Podman Volumes API
  slug: podman-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-volumes-api-openapi.yml
- filename: podman-volumes-compat-api-openapi.yml
  format: yaml
  label: Podman volumes (compat) API
  slug: podman-volumes-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podman/openapi/podman-volumes-compat-api-openapi.yml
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
  domain: podman.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 09:26:23 2027 GMT
  host: podman.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 18:33:26 2027 GMT
  host: docs.podman.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Podman Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Podman, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Podman
provider_slug: podman
slug: podman-domain-security
source_filename: podman-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: podman.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 09:26:23 2027 GMT\n  hsts: false\n- host: docs.podman.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:33:26 2027 GMT\n  hsts: false\ndomains:\n- domain: podman.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/podman/security/podman-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud-Native
- Containers
- DevOps
- OCI
- Open Source
---

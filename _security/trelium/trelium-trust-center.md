---
certification_count: 1
certifications:
- SOC 2
description: ''
kind: trust-center
layout: security
name: Trelium Trust Center
name_suffix: Trust Center
overview: Trelium maintains a public trust center documenting SOC 2 compliance.
provider_name: Trelium
provider_slug: trelium
slug: trelium-trust-center
source_filename: trelium-trust-center.yml
source_heading: Trust Center
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nprobe: true\nsource: https://www.trelium.com/security\nurl: https://www.trelium.com/security\ncertifications:\n- SOC 2\nevidence:\n- source: https://www.trelium.com/security\n  keywords:\n  - soc 2\n  - trust center\ntrust_center: https://trust.trelium.com\nplatform: self-hosted-or-unknown\ncertification_status:\n- name: SOC 2 Type II\n  status: in progress\n  evidence: https://trust.trelium.com/?tab=compliance\nsubprocessors:\n- name: Datadog\n  purpose: 'Application logs, metrics, distributed traces, and infrastructure telemetry from Questom''s production systems. Log records may incidentally include user identifiers (e.g., user IDs, email addresses) when emitted by application code. Datadog acts as a sub-processor under our DPA and is SOC 2 Type II, ISO 27001, and HIPAA-attested (source: trust.datadoghq.com).'\n- name: GitHub\n  purpose: 'Source code, repository metadata, GitHub Actions CI logs, Issues/PRs, and developer commit\
  \ history for Questom Inc. Repositories contain proprietary application source (sensitive IP). Customer-owned PII is not intentionally stored. GitHub is SOC 2 Type II and ISO 27001 attested (source: ghec.github.trust.page).'\n- name: Google Workspace\n  purpose: 'Identity (Workspace user accounts), corporate email (Gmail), shared documents/spreadsheets/slides (Drive), calendars, and meeting recordings for Questom employees. Inbound email from customers and partners may contain customer-owned PII. Google Workspace is SOC 1/2/3, ISO 27001, ISO 27017/18, ISO 27701, and HIPAA-attested (source: cloud.google.com/security/compliance).'\n- name: Intercom\n  purpose: 'Customer support and helpdesk: customer contact identifiers (including names and email addresses), support emails/chats/tickets, conversation metadata, and screenshots or attachments supplied for troubleshooting. May contain customer-owned personal or confidential business information.'\n- name: Okta\n  purpose: 'Identity provider\
  \ used to broker SSO for Questom''s product. Stores: end-user identities (email, name), group memberships, app assignments, SSO/SAML/OIDC configurations, and authentication logs. Customer end-users may federate via their own IdPs. Okta is SOC 2 Type II, ISO 27001, FedRAMP Moderate, and HIPAA-attested (source: trust.okta.com).'\n- name: PostHog\n  purpose: 'Product analytics events, session recordings, feature flag evaluations, and user identifiers from Questom''s web/app. Customer-end-user actions are captured as events keyed by user ID/email. PostHog is SOC 2 Type II, GDPR, and HIPAA-attested with US data residency option (source: posthog.com/security, trust.posthog.com).'\n- name: Resend\n  purpose: 'Transactional and broadcast email content for Questom''s product (auth/magic links, notifications, password reset, customer-facing emails). Recipient email addresses are customer-owned PII. Resend stores email metadata, content, delivery logs, and recipient addresses. Resend is SOC 2 Type\
  \ II compliant with TLS 1.3 in transit, encryption at rest, and row-level encryption for sensitive collections (source: resend.com/security, resend.com/security/soc-2).'\nnote: SOC 2 Type II audit is in progress, not completed (trust.trelium.com shows \"SOC 2 Type 2 In progress\"; docs say \"As of November 2026\"). Trust center lists a Q2 2026 pentest (request access) and a published subprocessor table. Legal entity Questom Inc.\nplatform_evidence: Trust center page says \"Monitored and Powered by\" with a link to oneleet.com (Oneleet), which is not in the platform vocabulary.\nsubprocessor_count: 7\nsubprocessors_url: https://trust.trelium.com/?tab=subprocessors\n"
source_yaml_url: https://artifacts.apis.io/trelium/security/trelium-trust-center.yml
summary_line: SOC 2
tags:
- Company
- AI Agents
- Workflow Automation
- Back Office Automation
- Browser Agents
- Order Entry
- Invoice Processing
- Promotional Products
trust_url: https://www.trelium.com/security
---

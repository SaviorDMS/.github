# Development Roadmap

SaviorDMS is developed using a local-first approach. Core document management
features must work on the user's device and with external storage without requiring
a server or cloud connection.

## Phase 1: Local document core

Build the minimum usable document management foundation.

- Device-first document scanning and import
- Drag-and-drop and email ingestion
- OCR and local full-text indexing
- Device-side encryption
- File metadata, tags, categories, and custom fields
- Folder and document type management
- File previews and duplicate detection
- Automatic file versioning
- Trash and document recovery
- Local search and filtering

## Phase 2: Local storage and backup

Make documents persistent and recoverable across devices and storage media.

- Management of documents on local disks and external storage
- Portable encrypted document indexes
- Recovery tools for damaged or missing data
- Multi-destination backups
- Restore tests and integrity checks
- Configurable synchronization policies
- Support for local storage backends
- Offline operation and conflict handling

## Phase 3: Privacy-preserving cloud synchronization

Add optional cloud storage without making the cloud a prerequisite.

- Encrypted upload to configured cloud storage
- End-to-end encrypted synchronization
- Device-side processing before upload
- Cloud object storage and S3-compatible backends
- Optional import and export tools
- REST API for optional integrations
- Webhooks and integration plugins
- Modular plugin architecture

## Phase 4: Workflow and automation

Add business workflows while keeping local use independent.

- Document review and approval workflows
- Digital signatures and approval records
- Deadline and retention notifications
- Contract and compliance deadline management
- Retention policies and automated deletion
- Automated document classification and tagging
- Saved searches and subscriptions
- Rules engine
- Virus scanning and isolated document previews

## Phase 5: Organization and enterprise features

Expand from individual and small-team use to larger organizations.

- Tenant and organization isolation
- Audit logs
- User, role, and group management
- Document and folder permission management
- Single sign-on and multi-factor authentication
- GDPR export, deletion, and compliance reporting
- Mobile and offline access
- Mobile device and external storage synchronization
- High availability and horizontal scaling
- Monitoring, logging, and administrator dashboards

## Phase 6: Central server

The central server is a long-term optional deployment mode, not a requirement for
local-first document management.

- Central document repository
- Server-side ingestion, OCR, and indexing
- Fine-grained rights and role management
- Attribute- and policy-based access control
- Organization, department, and tenant administration
- Server-side audit trails and compliance reports
- Managed backup and retention
- Secure sharing and external collaboration
- Enterprise identity provider integration
- High availability and disaster recovery
- Optional managed cloud hosting


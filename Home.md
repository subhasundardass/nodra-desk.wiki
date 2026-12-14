# Nodra Desk

**A metadata-driven application framework for building business and ERP applications.**

Nodra Desk is a Go-based framework designed to build business applications using configurable DocTypes, database-backed document storage, reusable platform services, and a modern frontend.

## What is Nodra Desk?

Nodra Desk provides the foundation for building custom business applications without having to implement common infrastructure repeatedly.

Its main capabilities include:

- Metadata-driven DocTypes.
- Automatic database schema creation and synchronization.
- Document CRUD and child-table relationships.
- SQLite and PostgreSQL support.
- Application modules and reusable platform services.
- Runtime document and resource APIs.
- Framework-level metadata and migrations.

## Getting Started

Follow these guides in order:

1. Installation and prerequisites
2. Database creation and configuration
3. Creating your first application
4. Creating your first DocType
5. Publishing DocTypes
6. Running database migrations
7. Building application modules
8. Connecting the frontend

## Architecture

Nodra Desk separates framework infrastructure from application-specific business logic.

- **Platform:** Core framework capabilities.
- **Modules:** Business application functionality.
- **Metadata:** DocType definitions and registry.
- **Documents:** Document storage and operations.
- **Schema:** Database schema mapping and synchronization.
- **Frontend:** Application interface.

## Documentation

The Wiki will contain practical guides, architecture references, examples, and development instructions.

## Project

GitHub repository: https://github.com/subhasundardass/nodra-desk
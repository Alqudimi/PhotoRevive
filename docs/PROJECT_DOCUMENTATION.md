# Project documentation

## Overview

PhotoRevive is a TypeScript full-stack application with client components, a server, shared code, Drizzle configuration, and an existing set of API, developer, design, installation, and user guides.

## Development workflow

Install dependencies with npm, follow `DEVELOPER_GUIDE.md` for the local server workflow, and run the project's type-check/build commands before deployment. Keep `API_DOCUMENTATION.md`, `USER_GUIDE.md`, and this document synchronized with route changes.

## Processing and privacy

Document accepted image formats, processing limits, output quality, error states, and retention behavior for every image feature. Use secure uploads, avoid logging image contents, and remove temporary files after processing.

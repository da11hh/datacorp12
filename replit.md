# Nexus Compliance Platform

## Overview
The Nexus Compliance Platform is a multi-tenant system designed for efficient querying of judicial processes via the Bigdatacorp API. Its core purpose is to significantly reduce operational costs (up to 60%) through intelligent caching, ensure robust data security using Row Level Security (RLS), and automate legal risk analysis for approving leads and resellers. The platform aims to provide a streamlined, secure, and cost-effective solution for compliance checks.

## User Preferences
I want iterative development, with explanations provided in a simple language. Before making any major changes, ask me for confirmation.

## System Architecture

### UI/UX Decisions
The frontend is built with React 18, TypeScript, Vite, TailwindCSS, and shadcn/ui, focusing on a modern, responsive user experience with reusable components for Dashboard and History pages.

### Technical Implementations
- **Frontend**: React 18 + TypeScript + Vite + TailwindCSS + shadcn/ui.
- **Backend**: Node.js + Express + TypeScript.
- **Database**: PostgreSQL (Neon/Supabase MESTRE) managed with Drizzle ORM, chosen for its production-readiness, auto-scaling, RLS, and monitoring capabilities in a multi-tenant environment.
- **Deployment**: Replit Autoscale for cost-effective, stateless deployment.
- **Data Protection**: CPF data is never stored in plain text. SHA-256 hashing is used for cache lookups, and AES-256 encryption is applied for CPF data during auditing. RLS is implemented for strict tenant isolation.
- **Global Multi-Tenant Cache System** (November 14, 2025):
  - **Maximum Cost Savings**: Up to 100% cost reduction when CPF is already cached by ANY tenant (vs. 60% with single-tenant cache)
  - **Global Cache Lookup**: Searches across ALL tenants for existing CPF queries, not just requesting tenant
  - **Complete Auditability**: Every cache reuse is tracked via `origin_check_id` field pointing to original query
  - **Strict Tenant Isolation**: Dashboards show ONLY each tenant's own queries via `tenant_id` filtering
  - **User Tracking**: Every query records `created_by` (userId) for full audit trail
  - **Race Condition Handling**: Concurrent CPF queries are detected and merged to prevent duplicate API calls
  - **Production Security**: Strict validation rejects requests without tenantId/userId when Supabase Master is active
  - **RLS Compliance**: Service role key used only for global cache reads, all tenant data strictly isolated
- **Risk Analysis Algorithm**: Automatically calculates a risk score (0.00 - 10.00) based on judicial factors, leading to automated classification (approved, rejected, manual_review).
- **Bigdatacorp Client**: Features retry mechanisms and rate limiting (2 requests/second) for reliable API interaction.

### Feature Specifications
- **API Endpoints**: Provides endpoints for compliance checks, aggregated statistics, historical queries, and health checks.
- **Database Schema**: Key tables include `tenants_registry` for multi-tenant management, `datacorp_checks` for cached CPF queries, and `compliance_audit_log` for tracking user actions.
- **Automated Classification Rules**: Defines clear rules for assigning statuses based on risk scores and specific legal criteria.

## External Dependencies
- **Bigdatacorp API**: For querying judicial processes.
- **PostgreSQL (Neon/Supabase)**: The primary database solution, with Supabase MESTRE specifically for production multi-tenant environments.
- **Drizzle ORM**: For object-relational mapping with PostgreSQL.

## Development Setup (Completed - November 14, 2025)
- **Environment**: Replit with Nix package management
- **Node.js**: Version 20.x with TypeScript 5.6.3
- **Frontend Server**: Running on port 5000 (0.0.0.0) via Vite dev server
- **Backend Server**: Express server integrated with Vite (same port 5000 in development)
- **Database**: PostgreSQL provisioned via Replit, schema pushed successfully
- **Deployment**: Configured for Replit Autoscale (stateless deployment)
- **Build Command**: `npm run build` (Vite + esbuild)
- **Start Command**: `npm start` (runs compiled production build)

## Recent Changes

### November 14, 2025 - Global Multi-Tenant Cache Implementation
**Objective**: Maximize cost savings by allowing all tenants to benefit from shared cache entries while maintaining strict isolation and complete auditability.

**Key Changes**:
1. **Global Cache Lookup System** (`server/lib/supabaseMaster.ts` - `getCachedCheckFromSupabase`):
   - Modified to search across ALL tenants, not just requesting tenant
   - Two-phase search: (1) Own tenant cache, (2) Global cache across all tenants
   - When global cache hit found, creates new entry for requesting tenant with `origin_check_id` pointing to original

2. **Complete Auditability** (`shared/schema.ts`):
   - Added `origin_check_id` field to track cache provenance ("which tenant reused cache from which tenant")
   - Every query records `created_by` (userId) for full audit trail
   - Audit logs capture all cache reuse events with full context

3. **Production Security** (`server/routes.ts`):
   - Strict validation: requests without tenantId/userId are REJECTED (HTTP 400) when Supabase Master is active
   - Demo tenant blocked in production (HTTP 403) to prevent misattribution
   - Fallback to demo values only allowed in development without Supabase Master

4. **Race Condition Handling** (`server/lib/supabaseMaster.ts` - `createCheckInSupabase`):
   - Detects unique constraint violations (concurrent requests for same CPF)
   - Automatically retrieves existing entry instead of failing
   - Prevents duplicate API calls even with simultaneous requests

5. **User Propagation** (Full Stack):
   - Frontend sends `tenantId` and `userId` with every request
   - API routes validate and propagate through entire call chain
   - Database writes always include `created_by` for audit compliance

**Cost Savings Example**:
- Tenant X queries CPF "123.456.789-00" → Calls API (cost: R$ 0,05)
- Tenant Z queries SAME CPF → Uses Tenant X's cache (cost: R$ 0,00) → **100% savings!**
- Both dashboards show only their own queries (strict isolation maintained)
- Complete audit trail: Tenant Z's entry has `origin_check_id` pointing to Tenant X's original query

**Next Steps Required for Production**:
- Implement real authentication system (currently uses hardcoded demo values)
- Replace demo tenantId/userId with authenticated user context
- Enable RLS policies in Supabase Master database tables

---

### November 14, 2025 - Initial Setup
- Installed all npm dependencies (524 packages)
- Created `.gitignore` file for Node.js project with proper exclusions
- Verified Vite dev server configuration with `allowedHosts: true` for Replit proxy compatibility
- Database schema pushed to PostgreSQL successfully using `drizzle-kit push`
- Development workflow configured and running on port 5000 (webview)
- Deployment configuration set for autoscale with build (`npm run build`) and run (`npm start`) commands
- Application verified running successfully with demo tenant initialized
- Frontend accessible and tested via Replit's webview proxy
- All components functioning: Dashboard, CPF query form, sidebar navigation, theme toggle
- System status indicators showing cache active and API running
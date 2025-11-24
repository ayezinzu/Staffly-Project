# Staffly Web Application - Project Plan

## JavaScript Integration & Backend Development (Webflow + Supabase)

**Date:** November 24, 2025  
**Project Duration:** 6-8 weeks  
**Frontend:** Already built on Webflow  
**Backend:** Supabase

---

## 1. Executive Summary

Staffly is a comprehensive web-based recruitment management platform with a **Webflow frontend**. This project focuses on integrating JavaScript functionality using the **Finsweet Developer Starter** template and implementing a complete **Supabase backend** for authentication, database operations, and real-time features.

The frontend is already designed and built in Webflow. Our work will involve:

- Setting up Supabase backend (database, authentication, storage)
- Writing custom JavaScript to connect Webflow pages to Supabase
- Implementing all dynamic features (CRUD operations, real-time updates, file uploads)
- User authentication and role-based access control
- Form submissions and data validation

### Key Objectives

- Connect Webflow frontend with Supabase backend
- Implement secure authentication and authorization
- Enable dynamic data operations across all modules
- Set up file storage for resumes and documents
- Implement real-time updates for interviews and notifications
- Ensure seamless user experience with proper error handling

---

## 2. Project Scope

### 2.1 Development Focus

✅ **Frontend:** Already completed in Webflow (no changes needed)  
🔧 **JavaScript Integration:** Custom TypeScript/JavaScript using Finsweet template  
🔧 **Backend:** Supabase setup (PostgreSQL database, Auth, Storage, Edge Functions)  
🔧 **Deployment:** JavaScript hosted on CDN, Supabase cloud-hosted

### 2.2 Core Modules

#### **Module 1: Dashboard**

- Overview of key metrics (active jobs, candidates, interviews)
- Quick access to recent activities
- Visual analytics and statistics

#### **Module 2: Jobs Management**

- Multi-step job creation workflow (4 steps)
- Job listing with search and filters
- Detailed job view page
- Job editing capabilities (3-step process)
- Job post preview functionality
- Job applicants tracking
- Success confirmations and status updates

#### **Module 3: Candidates Management**

- Comprehensive candidate database
- Advanced search and filtering
- Detailed candidate profiles
- Candidate status management (dropdown with multiple stages)
- Package/compensation tracking
- Status change workflows
- Document management

#### **Module 4: Clients Management**

- Client directory/home page
- Detailed client profiles
- Client-job associations
- Communication history
- Client dashboard access

#### **Module 5: Interviews**

- Interview scheduling interface
- Interview calendar view
- Meeting details page
- Reschedule functionality
- Cancel interview workflow
- Interview status tracking
- Meeting room/link management

#### **Module 6: Profile & Settings**

- User profile management
- Account settings
- Notification preferences
- Security settings


---

## 3. Technical Architecture

### 3.1 Technology Stack

#### **Frontend (Already Built)**

- **Platform:** Webflow (No-code website builder)
- **Design:** Fully designed and responsive
- **Hosting:** Webflow hosting
- **Status:** ✅ Complete

#### **JavaScript Layer (Our Work)**

- **Template:** Finsweet Developer Starter
- **Language:** TypeScript
- **Bundler:** esbuild (included in template)
- **Development:** Local development with live reload
- **Utilities:** @finsweet/ts-utils for Webflow helpers
- **Build Output:** Minified JavaScript files
- **Hosting:** CDN (jsDelivr via GitHub releases or custom CDN)

#### **Backend (Supabase)**

- **Database:** PostgreSQL (managed by Supabase)
- **Authentication:** Supabase Auth (email/password, magic links, OAuth)
- **Storage:** Supabase Storage (for resumes, documents, profile photos)
- **Realtime:** Supabase Realtime (WebSocket connections)
- **Edge Functions:** Deno-based serverless functions (for complex logic)
- **API:** Auto-generated RESTful API + PostgreSQL functions
- **Hosting:** Supabase Cloud (fully managed)

#### **Third-Party Services**

- **Email:** Supabase Auth handles auth emails + Custom SMTP for notifications
- **CDN:** GitHub + jsDelivr (free) or Cloudflare Workers
- **Monitoring:** Supabase Dashboard + optional Sentry for JS errors

### 3.2 System Features

#### **Authentication & Authorization**

- Secure login/logout
- Role-based access control (Admin, Recruiter, Client)
- Password reset functionality
- Session management

#### **Data Management**

- CRUD operations for all entities
- Real-time status updates
- Search and filtering capabilities
- Data export (CSV/PDF)

#### **File Management**

- Resume/CV uploads
- Document storage
- Profile photo uploads
- File preview capabilities

#### **Email Notifications**

- Email notifications for key events
- Interview reminders
- Status change alerts

---

## 4. Development Phases

### **Phase 1: Backend Setup & Authentication** (Week 1-2)

#### Deliverables:

- Supabase project setup
- Complete database schema
- Authentication system
- Development environment configured
- JavaScript build system ready

#### Tasks:

**Supabase Setup:**

- Create Supabase project
- Design and implement database schema (all tables, relationships, RLS policies)
- Set up authentication (email/password, magic links)
- Configure Row Level Security (RLS) policies for all tables
- Set up storage buckets for file uploads
- Create database functions and triggers for automation

**JavaScript Setup:**

- Configure Finsweet Developer Starter template
- Set up Supabase JavaScript client
- Configure environment variables
- Set up local development server
- Create utility functions for API calls
- Implement authentication helpers

**Authentication Module:**

- Login page integration
- Signup/registration flow
- Password reset functionality
- Session management
- Protected route handling
- Role-based access control (Admin, Recruiter, Client)

---

### **Phase 2: Dashboard & Jobs Module** (Week 2-3)

#### Deliverables:

- Dynamic dashboard with real data
- Complete jobs CRUD functionality
- Multi-step form handling

#### Tasks:

**Dashboard Page:**

- Fetch and display metrics (total jobs, candidates, upcoming interviews)
- Implement recent activities feed from database
- Create dynamic charts/visualizations
- Quick action buttons connected to other pages

**Jobs Management:**

- Multi-step job creation form (4 steps)
  - Form validation on each step
  - Data persistence in Supabase
  - Progress indicator
- Job listing page with Supabase data
  - Pagination
  - Search functionality
  - Filter by status, client, date
  - Sort options
- Job detail page
  - Fetch job data from Supabase
  - Display all job information
  - Edit/delete actions
- Job editing (3-step workflow)
  - Pre-populate form with existing data
  - Update operations
  - Success notifications
- Job preview functionality
- Job applicants view integration

---

### **Phase 3: Candidates & Clients Module** (Week 3-4)

#### Deliverables:

- Complete candidates management
- Client management system
- File upload functionality

#### Tasks:

**Candidates Management:**

- Candidates listing page
  - Fetch from Supabase with pagination
  - Search by name, email, skills
  - Filter by status, job, date
  - Sort options
- Detailed candidate profile page
  - Display all candidate information
  - Resume/CV upload to Supabase Storage
  - Download resume functionality
  - Application history
- Candidate status management
  - Status dropdown with all stages
  - Status change workflow
  - Automatic notifications on status change
  - Activity logging
- Package/compensation tracking
- Add notes and comments
- Link candidates to jobs

**Clients Management:**

- Client directory page
  - List all clients from Supabase
  - Search and filter functionality
  - Add new client form
- Client detail page
  - Display client information
  - Associated jobs listing
  - Edit client information
  - Activity history
- Client CRUD operations
  - Create, Read, Update, Delete
  - Form validation

**File Management:**

- Resume upload using Supabase Storage
- Document upload functionality
- File preview capabilities
- Secure file access with signed URLs

---

### **Phase 4: Interviews & Profile Settings** (Week 4-5)

#### Deliverables:

- Interview scheduling system
- Profile management
- Email notifications

#### Tasks:

**Interviews Module:**

- Interview scheduling interface
  - Create interview form
  - Select candidate and job
  - Date/time picker
  - Meeting link/location
- Interview listing page
  - Calendar view or list view
  - Filter by status, date, candidate
  - Upcoming interviews highlight
- Meeting details page
  - Display interview information
  - Join meeting link
  - Interview notes
- Reschedule functionality
  - Update date/time
  - Send notifications
  - Log reschedule history
- Cancel interview workflow
  - Cancellation reason
  - Update status
  - Notify participants
- Interview status tracking
  - Scheduled, Completed, Cancelled, Rescheduled

**Profile Settings:**

- User profile page
  - Display user information
  - Edit profile details
  - Profile photo upload
- Password change functionality
- Notification preferences
- Account settings

**Email Notifications:**

- Interview scheduled emails
- Interview reminder emails
- Status change notifications
- Welcome emails
- Password reset emails
- Configure Supabase Auth email templates

---

### **Phase 5: Real-time Features & Polish** (Week 5-6)

#### Deliverables:

- Real-time updates
- Advanced search
- Performance optimization
- Error handling

#### Tasks:

**Real-time Features:**

- Implement Supabase Realtime subscriptions
- Live updates for dashboard metrics
- Live candidate status changes
- Activity feed real-time updates

**Advanced Features:**

- Global search across all modules
- Export data to CSV/PDF
- Bulk actions (bulk status updates)
- Advanced filtering and sorting
- Data caching for performance

**Polish & Optimization:**

- Loading states and skeleton screens
- Error handling and user-friendly messages
- Form validation feedback
- Success/error toast notifications
- Performance optimization (lazy loading, code splitting)
- Cross-browser testing

---

### **Phase 6: Testing, Documentation & Deployment** (Week 6-8)

#### Deliverables:

- Tested application
- JavaScript files deployed to CDN
- Complete documentation
- Training materials

#### Tasks:

**Testing:**

- Test all CRUD operations
- Test authentication flows
- Test file uploads/downloads
- Test real-time features
- Test all form validations
- Security testing (RLS policies)
- Performance testing
- Cross-browser compatibility testing
- Mobile device testing

**Deployment:**

- Build production JavaScript files
- Deploy to CDN (GitHub releases + jsDelivr or custom)
- Update Webflow pages with production script URLs
- Configure Supabase production environment
- Set up environment variables
- Domain configuration (if needed)
- SSL/HTTPS verification

**Documentation:**

- Code documentation
- Supabase schema documentation
- API endpoints documentation
- Deployment guide
- User manual with screenshots
- Admin guide
- Troubleshooting guide

**Training & Handover:**

- Admin training session (2 hours)
- Walkthrough of all features
- Supabase dashboard training
- How to manage users
- How to view logs and errors
- Handover of credentials and access

---

## 5. Key Features Breakdown

### 5.1 User Roles & Permissions

| Feature             | Admin | Recruiter | Client (View-only) |
| ------------------- | ----- | --------- | ------------------ |
| Dashboard Access    | ✓     | ✓         | ✓ (Limited)        |
| Create Jobs         | ✓     | ✓         | ✗                  |
| Edit Jobs           | ✓     | ✓         | ✗                  |
| View Jobs           | ✓     | ✓         | ✓ (Own jobs)       |
| Manage Candidates   | ✓     | ✓         | ✓ (View only)      |
| Schedule Interviews | ✓     | ✓         | ✗                  |
| Manage Clients      | ✓     | ✓         | ✗                  |
| User Management     | ✓     | ✗         | ✗                  |

### 5.2 Detailed Feature List

#### **Jobs Module**

- ✅ Multi-step job creation (4 steps)
- ✅ Job information (title, description, requirements)
- ✅ Compensation and benefits
- ✅ Job settings and preferences
- ✅ Job preview before publishing
- ✅ Edit existing jobs (3-step workflow)
- ✅ Job status management (Draft, Active, Closed, On Hold)
- ✅ View job applicants
- ✅ Search and filter jobs
- ✅ Success confirmations

#### **Candidates Module**

- ✅ Candidate directory with search
- ✅ Advanced filtering options
- ✅ Detailed candidate profiles
- ✅ Resume/CV upload and viewing
- ✅ Status tracking (Applied, Screening, Interview, Offer, Hired, Rejected)
- ✅ Status change workflows with dropdown
- ✅ Package/compensation details
- ✅ Notes and comments
- ✅ Application history
- ✅ Email communication

#### **Clients Module**

- ✅ Client directory
- ✅ Client profile pages
- ✅ Contact information management
- ✅ Associated jobs listing
- ✅ Client notes and history
- ✅ Search and filter clients

#### **Interviews Module**

- ✅ Interview scheduling
- ✅ Calendar view
- ✅ Meeting details page
- ✅ Interview status tracking
- ✅ Reschedule functionality
- ✅ Cancel interview with reason
- ✅ Email notifications
- ✅ Meeting link management
- ✅ Interview feedback

#### **Dashboard**

- ✅ Key metrics overview
- ✅ Active jobs count
- ✅ Candidates in pipeline
- ✅ Upcoming interviews
- ✅ Recent activities
- ✅ Quick action buttons

---

## 6. Timeline & Milestones

| Milestone | Deliverable                     | Timeline | Status  |
| --------- | ------------------------------- | -------- | ------- |
| M1        | Supabase Setup & Authentication | Week 2   | Pending |
| M2        | Dashboard & Jobs Module         | Week 3   | Pending |
| M3        | Candidates & Clients Module     | Week 4   | Pending |
| M4        | Interviews & Profile Settings   | Week 5   | Pending |
| M5        | Real-time Features & Polish     | Week 6   | Pending |
| M6        | Testing & Deployment            | Week 8   | Pending |

### Development Schedule

```
Week 1-2:   ████████████░░░░░░░░░░░░░░░░  Backend Setup & Auth
Week 2-3:   ░░░░░░░░░░░████████░░░░░░░░░  Dashboard & Jobs
Week 3-4:   ░░░░░░░░░░░░░░░░████████░░░░  Candidates & Clients
Week 4-5:   ░░░░░░░░░░░░░░░░░░░░░███████  Interviews & Profile
Week 5-6:   ░░░░░░░░░░░░░░░░░░░░░░░░████  Real-time & Polish
Week 6-8:   ░░░░░░░░░░░░░░░░░░░░░░░░░░██  Testing & Deploy
```

### Weekly Breakdown

**Week 1:** Supabase project + Database schema + Auth setup + JS environment  
**Week 2:** Complete authentication flow + Dashboard metrics + Job creation  
**Week 3:** Jobs listing/editing + Job applicants + Client management  
**Week 4:** Candidates CRUD + File uploads + Status workflows  
**Week 5:** Interview scheduling + Reschedule/cancel + Profile settings  
**Week 6:** Real-time updates + Notifications + Performance optimization  
**Week 7:** Comprehensive testing + Bug fixes + Documentation  
**Week 8:** Production deployment + Training + Final handover

---

## 7. Deliverables

### 7.1 JavaScript Codebase

- Complete TypeScript source code (Finsweet template structure)
- All integration modules organized by feature
- Utility functions for Supabase operations
- Build configuration files
- Development and production environments
- GitHub repository with version control
- README with setup instructions

### 7.2 Supabase Backend

- Complete PostgreSQL database schema
- All tables with proper relationships
- Row Level Security (RLS) policies configured
- Database functions and triggers
- Storage buckets configured
- Authentication settings
- API endpoints documentation
- Backup and migration scripts

### 7.3 Deployed Application

- JavaScript files hosted on CDN (production-ready)
- Script tags for Webflow pages
- Supabase project (cloud-hosted)
- Environment variables configuration
- SSL/HTTPS enabled
- Production domain configured

### 7.4 Documentation

- **Technical Documentation:**
  - Architecture overview
  - Supabase schema with ERD diagram
  - JavaScript modules documentation
  - API endpoints and usage
  - Environment setup guide
- **Deployment Documentation:**
  - How to update JavaScript files
  - How to deploy to CDN
  - Supabase management guide
  - Backup and restore procedures

### 7.5 Training & Support

- 2-hour live training session for admin users
- Bug fixes for critical issues
- Email/Slack support during business hours

---

## 8. Post-Launch Support

### 8.1 Ongoing Maintenance (Optional)

- Monthly retainer for continuous support
- Feature enhancements and updates
- Security patches and updates
- Performance monitoring
- Monthly reports


---

## 9. Investment Summary

### 9.1 Development Cost Structure

**Total Project Cost:** $5400 - $6600 ( Based on $60/hour )
**Total Estimated Hours:** 90-110 hours

#### Hourly Breakdown by Phase:

| Phase                                       | Duration | Est. Hours | Percentage |
| ------------------------------------------- | -------- | ---------- | ---------- |
| **Phase 1:** Backend Setup & Authentication | Week 1-2 | 18-22 hrs  | 20%        |
| **Phase 2:** Dashboard & Jobs Module        | Week 2-3 | 18-22 hrs  | 20%        |
| **Phase 3:** Candidates & Clients Module    | Week 3-4 | 16-20 hrs  | 18%        |
| **Phase 4:** Interviews & Profile Settings  | Week 4-5 | 16-20 hrs  | 18%        |
| **Phase 5:** Real-time Features & Polish    | Week 5-6 | 12-14 hrs  | 13%        |
| **Phase 6:** Testing & Deployment           | Week 6-8 | 10-14 hrs  | 11%        |

#### Detailed Hour Breakdown:

**Phase 1 (18-22 hours):**

- Supabase project setup & database schema: 6 hrs
- Row Level Security policies configuration: 4 hrs
- Authentication system integration: 5 hrs
- Development environment setup: 2 hrs
- Storage buckets & file upload configuration: 3 hrs

**Phase 2 (18-22 hours):**

- Dashboard metrics & analytics: 5 hrs
- Multi-step job creation form: 8 hrs
- Jobs listing with filters/search: 5 hrs
- Job detail & edit pages: 4 hrs
- Client management CRUD: 3 hrs

**Phase 3 (16-20 hours):**

- Candidates listing & search: 5 hrs
- Candidate detail page: 4 hrs
- Candidate status workflows: 5 hrs
- File upload/download functionality: 4 hrs
- Client directory & detail pages: 3 hrs

**Phase 4 (16-20 hours):**

- Interview scheduling interface: 5 hrs
- Interview listing & calendar view: 5 hrs
- Reschedule/cancel workflows: 4 hrs
- Email notification system: 5 hrs
- Profile settings page: 2 hrs

**Phase 5 (12-14 hours):**

- Real-time subscriptions setup: 5 hrs
- Advanced search & filtering: 4 hrs
- Performance optimization: 3 hrs
- UI polish & loading states: 2 hrs

**Phase 6 (10-14 hours):**

- Feature testing & QA: 5 hrs
- Bug fixes & refinements: 4 hrs
- Documentation: 3 hrs
- Deployment & client training: 2 hrs

#### Development Efficiency Factors:

- ✅ **Finsweet Starter Template:** Pre-configured build system and TypeScript setup saves setup time
- ✅ **Supabase Platform:** Auto-generated REST APIs, built-in authentication, and managed database eliminate backend infrastructure work
- ✅ **Webflow Integration:** Frontend already complete with professional design—focus purely on JavaScript logic
- ✅ **Modular Architecture:** Once core CRUD patterns are established, similar modules (Jobs → Candidates → Clients) are implemented rapidly
- ✅ **Modern Development Stack:** TypeScript, hot reload, and automated builds accelerate development and reduce debugging time

#### Payment Milestones:

- **Milestone 1 (25%):** Upon project kickoff and completion of Phase 1
- **Milestone 2 (25%):** Completion of Phase 2 (Dashboard & Jobs)
- **Milestone 3 (25%):** Completion of Phase 3 & 4 (Candidates, Clients, Interviews)
- **Milestone 4 (25%):** Final delivery, testing, and deployment

### 9.2 Additional Costs (Client-Paid)

**Infrastructure Costs:**

- **Webflow Hosting:** Already included (existing Webflow plan)
- **Supabase:**
  - Free tier: $0/month (includes 500MB database, 1GB storage, 50K monthly active users)
  - Pro tier: $25/month (recommended for production - includes 8GB database, 100GB storage, daily backups)
- **CDN Hosting:**
  - GitHub + jsDelivr: Free
  - OR Cloudflare Workers: $5/month (optional, for better performance)
- **Custom Domain Email (optional):** ~$5-15/month (for custom email notifications)

**Estimated Monthly Operating Cost:**

- **Minimum (Free Tier):** $0/month (Supabase free tier + free CDN)
- **Recommended (Production):** $25-35/month (Supabase Pro + optional Cloudflare)

**One-Time Costs:**

- Domain verification for email (if needed): $0 (DNS setup only)
- SSL Certificate: Free (included with Webflow & Supabase)

---


## Appendix A: Technology Stack Details

### JavaScript Dependencies (Finsweet Starter)

```json
{
  "dependencies": {
    "@finsweet/ts-utils": "^0.40.0",
    "@supabase/supabase-js": "^2.39.0"
  },
  "devDependencies": {
    "@changesets/changelog-git": "^0.2.0",
    "@changesets/cli": "^2.27.12",
    "@finsweet/eslint-config": "^3.0.3",
    "@finsweet/tsconfig": "^1.4.2",
    "@playwright/test": "^1.50.1",
    "esbuild": "^0.24.2",
    "typescript": "^5.7.3"
  }
}
```

### Supabase Client Setup

```typescript
import { createClient } from "@supabase/supabase-js";

const supabaseUrl = "https://your-project.supabase.co";
const supabaseKey = "your-anon-key";
const supabase = createClient(supabaseUrl, supabaseKey);
```

### Build Configuration

The Finsweet template uses esbuild for bundling:

- Development: `pnpm dev` (runs on localhost:3000 with live reload)
- Production: `pnpm build` (outputs minified JS to /dist)
- Multiple entry points supported for different pages

---

## Appendix B: Supabase Database Schema

### Core Tables (to be created in Supabase)

#### **users** (extends Supabase Auth)

```sql
- id (uuid, primary key, references auth.users)
- email (text)
- full_name (text)
- role (enum: 'admin', 'recruiter', 'client')
- avatar_url (text)
- phone (text)
- created_at (timestamp)
- updated_at (timestamp)
```

#### **clients**

```sql
- id (uuid, primary key)
- name (text)
- company (text)
- email (text)
- phone (text)
- address (text)
- website (text)
- created_by (uuid, foreign key to users)
- created_at (timestamp)
- updated_at (timestamp)
```

#### **jobs**

```sql
- id (uuid, primary key)
- title (text)
- description (text)
- requirements (jsonb)
- compensation (jsonb)
- location (text)
- job_type (enum: 'full-time', 'part-time', 'contract', 'freelance')
- status (enum: 'draft', 'active', 'closed', 'on-hold')
- client_id (uuid, foreign key to clients)
- created_by (uuid, foreign key to users)
- created_at (timestamp)
- updated_at (timestamp)
- published_at (timestamp)
```

#### **candidates**

```sql
- id (uuid, primary key)
- first_name (text)
- last_name (text)
- email (text)
- phone (text)
- resume_url (text)
- skills (text[])
- experience_years (integer)
- current_company (text)
- current_position (text)
- linkedin_url (text)
- portfolio_url (text)
- status (enum: 'new', 'screening', 'interview', 'offer', 'hired', 'rejected')
- created_by (uuid, foreign key to users)
- created_at (timestamp)
- updated_at (timestamp)
```

#### **applications**

```sql
- id (uuid, primary key)
- job_id (uuid, foreign key to jobs)
- candidate_id (uuid, foreign key to candidates)
- status (enum: 'applied', 'screening', 'interview', 'offer', 'hired', 'rejected')
- applied_date (timestamp)
- cover_letter (text)
- expected_salary (numeric)
- created_at (timestamp)
- updated_at (timestamp)
```

#### **interviews**

```sql
- id (uuid, primary key)
- job_id (uuid, foreign key to jobs)
- candidate_id (uuid, foreign key to candidates)
- application_id (uuid, foreign key to applications)
- interviewer_id (uuid, foreign key to users)
- scheduled_at (timestamp)
- duration_minutes (integer)
- meeting_link (text)
- location (text)
- interview_type (enum: 'phone', 'video', 'in-person', 'technical')
- status (enum: 'scheduled', 'completed', 'cancelled', 'rescheduled')
- notes (text)
- feedback (jsonb)
- cancellation_reason (text)
- created_by (uuid, foreign key to users)
- created_at (timestamp)
- updated_at (timestamp)
```

#### **notes**

```sql
- id (uuid, primary key)
- entity_type (enum: 'candidate', 'job', 'client', 'interview')
- entity_id (uuid)
- content (text)
- created_by (uuid, foreign key to users)
- created_at (timestamp)
- updated_at (timestamp)
```

#### **email_logs**

```sql
- id (uuid, primary key)
- user_id (uuid, foreign key to users)
- email_type (enum: 'interview', 'status_change', 'application', 'system')
- recipient_email (text)
- subject (text)
- sent_at (timestamp)
- status (enum: 'sent', 'failed')
```

#### **activity_log**

```sql
- id (uuid, primary key)
- user_id (uuid, foreign key to users)
- action (text)
- entity_type (text)
- entity_id (uuid)
- metadata (jsonb)
- created_at (timestamp)
```

### Row Level Security (RLS) Policies

All tables will have RLS enabled with policies for:

- Admins: Full access to all data
- Recruiters: Access to data they created or are assigned to
- Clients: Read-only access to their own jobs and candidates

### Storage Buckets

- **resumes**: For candidate resume uploads (private)
- **documents**: For other documents (private)
- **avatars**: For user profile photos (public)

---

## Appendix C: Webflow Integration Approach

### How JavaScript Files Will Be Loaded

#### Development Mode

During development, scripts will be loaded from local server:

```html
<!-- In Webflow Custom Code (Page Settings > Custom Code > Before </body> tag) -->
<script src="http://localhost:3000/dashboard.js"></script>
```

#### Production Mode

After deployment, scripts will be loaded from CDN:

```html
<!-- Production CDN URL -->
<script src="https://cdn.jsdelivr.net/gh/your-username/staffly-js@latest/dist/dashboard.js"></script>
```

### Webflow Page Structure Requirements

Each Webflow page needs specific data attributes for JavaScript to work:

```html
<!-- Example: Jobs Listing Page -->
<div data-jobs-container>
  <div data-job-card data-job-id="{{job-id}}">
    <h3 data-job-title></h3>
    <p data-job-description></p>
    <button data-job-view>View Details</button>
  </div>
</div>

<!-- Example: Job Creation Form -->
<form data-form="create-job">
  <input type="text" name="title" data-field="title" required />
  <textarea name="description" data-field="description"></textarea>
  <button type="submit">Create Job</button>
</form>
```

### File Structure for JavaScript Project

```
developer-starter/
├── src/
│   ├── index.ts                    # Main entry (if global)
│   ├── auth/
│   │   ├── login.ts               # Login page logic
│   │   ├── signup.ts              # Signup page logic
│   │   └── auth-utils.ts          # Auth helpers
│   ├── dashboard/
│   │   └── index.ts               # Dashboard page
│   ├── jobs/
│   │   ├── list.ts                # Jobs listing page
│   │   ├── create.ts              # Job creation page
│   │   ├── edit.ts                # Job edit page
│   │   └── detail.ts              # Job detail page
│   ├── candidates/
│   │   ├── list.ts                # Candidates listing
│   │   ├── detail.ts              # Candidate detail
│   │   └── status.ts              # Status management
│   ├── clients/
│   │   ├── list.ts                # Clients listing
│   │   └── detail.ts              # Client detail
│   ├── interviews/
│   │   ├── list.ts                # Interviews listing
│   │   ├── schedule.ts            # Schedule interview
│   │   └── detail.ts              # Interview detail
│   ├── profile/
│   │   └── index.ts               # Profile settings
│   ├── utils/
│   │   ├── supabase.ts            # Supabase client
│   │   ├── helpers.ts             # Helper functions
│   │   └── validators.ts          # Form validation
│   └── types/
│       └── database.ts            # TypeScript types
├── bin/
│   └── build.js                   # Build configuration
├── dist/                          # Build output (production)
├── package.json
└── tsconfig.json
```

### Deployment Workflow

1. **Develop locally:**

   ```bash
   cd developer-starter
   pnpm install
   pnpm dev  # Runs on localhost:3000
   ```

2. **Test in Webflow:**

   - Add localhost script tags to Webflow pages
   - Test all functionality
   - Fix bugs and iterate

3. **Build for production:**

   ```bash
   pnpm build  # Creates minified files in /dist
   ```

4. **Deploy to CDN:**

   - Option A: GitHub releases + jsDelivr (automatic)
   - Option B: Upload to custom CDN (Cloudflare Workers)

5. **Update Webflow:**
   - Replace localhost URLs with production CDN URLs
   - Publish Webflow site

### Security Considerations

- Supabase API keys will be public (anon key) but protected by RLS
- Row Level Security policies prevent unauthorized access
- All sensitive operations require authentication
- File uploads validated on both client and server
- HTTPS enforced on all endpoints

---

## Appendix D: Development Tools & Workflow

### Required Software

- **Node.js** 18+ and **pnpm** package manager
- **Git** for version control
- **VS Code** (recommended IDE)
- **Webflow account** with Editor access
- **Supabase account** (free tier to start)

### Recommended VS Code Extensions

- Prettier (code formatting)
- ESLint (linting)
- Supabase (SQL syntax highlighting)
- Thunder Client (API testing)

### Development Workflow

**Daily Development:**

1. Write TypeScript code in `developer-starter/src/`
2. Run `pnpm dev` for live reload
3. Test in browser using localhost scripts
4. Commit changes to Git regularly

**Testing:**

- Manual testing in browser
- Console logs for debugging
- Supabase dashboard for database inspection
- Playwright for automated tests (optional)

**Deployment:**

1. Run `pnpm build` to create production files
2. Test production build locally
3. Deploy to CDN (GitHub or custom)
4. Update Webflow with new URLs
5. Test production site thoroughly

---

**This project plan is valid for 30 days from the date of issue.**

---

_Thank you for considering me for your Staffly web application project. I look forward to working together to bring this platform to life!_

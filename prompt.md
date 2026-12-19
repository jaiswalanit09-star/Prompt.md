# CRISISAI — ADVANCED FULL-STACK SCALABLE AI CRISIS MANAGEMENT PLATFORM

**Hackathon Track:** The Crisis Manager  
**Project Name:** CrisisAI  
**Project Type:** Scalable AI-Powered Crisis Management System

## 1. MAIN OBJECTIVE

Build a complete, functional, secure and scalable AI-powered Crisis Management Platform.

The application must support multiple concurrent users, handle increasing traffic, process incident reports, analyze crisis situations using Google Gemini AI and provide intelligent response recommendations.

IMPORTANT: This is not a frontend-only project. Build a properly connected frontend, backend, database, authentication system, AI services and scalable infrastructure.

## 2. FRONTEND ARCHITECTURE

Use:
- Next.js (latest stable version)
- TypeScript
- Tailwind CSS
- Modern component architecture
- Responsive UI

Design:
- Professional dark-themed dashboard.
- Modern AI-inspired interface.
- Smooth animations.
- Interactive charts.
- Mobile, tablet and desktop support.
- Professional sidebar navigation.
- Real-time loading and error states.

Every button, form, navigation link and dashboard component must work.

## 3. BACKEND ARCHITECTURE

Build a properly structured backend using Next.js server-side API routes.

Implement:
- RESTful API architecture.
- Separate business logic and API controllers.
- Authentication middleware.
- Authorization and role management.
- Input validation.
- Error handling.
- Request logging.
- Database service layer.
- Gemini AI service layer.
- API versioning.
- Secure session management.
- Centralized configuration.

All frontend operations must communicate with the actual backend.

Do not use fake API responses.

## 4. LOAD BALANCING AND HIGH TRAFFIC HANDLING

Implement a scalable architecture that can handle multiple concurrent users.

Include:

### Load Balancer
- Use a managed load-balancing solution or reverse proxy where appropriate.
- Distribute incoming requests across multiple backend instances.
- Support horizontal scaling.
- Configure health checks.
- Support automatic removal of unhealthy instances.
- Avoid a single application instance becoming a bottleneck.

### Horizontal Scaling
- Keep backend services stateless where possible.
- Support multiple application instances.
- Use shared persistent storage.
- Use shared session management where required.
- Ensure requests can be processed by different instances without losing user sessions.

### Traffic Management
- API rate limiting.
- Request throttling.
- Request timeouts.
- Retry handling with backoff.
- Protection against traffic spikes.
- Graceful degradation during high traffic.
- Proper HTTP status codes.

### Performance
- Database connection pooling.
- API response optimization.
- Pagination.
- Lazy loading.
- Query optimization.
- Caching frequently accessed data.

IMPORTANT: Configure a realistic architecture for the chosen hosting provider. Do not claim that load balancing or automatic scaling is active unless actually configured and tested.

## 5. CACHING SYSTEM

Implement Redis-compatible caching where appropriate.

Use caching for:
- Frequently accessed dashboard statistics.
- Repeated analytics queries.
- Non-sensitive application configuration.
- Frequently accessed incident summaries.

Include:
- Cache expiration.
- Cache invalidation.
- Cache miss handling.
- Safe fallback when cache is unavailable.

Do not cache sensitive user information improperly.

## 6. DATABASE ARCHITECTURE

Use Supabase PostgreSQL.

Create these tables:

### Users
- id
- name
- email
- role
- created_at

### Incidents
- id
- title
- description
- category
- location
- severity
- status
- reported_by
- created_at
- updated_at

### AI_Analysis
- id
- incident_id
- risk_assessment
- summary
- recommended_actions
- created_at

### Activity_Logs
- id
- user_id
- action
- created_at

### Notifications
- id
- user_id
- incident_id
- message
- read_status
- created_at

Database requirements:
- Proper foreign keys.
- Database indexes.
- Query optimization.
- Pagination.
- Connection pooling.
- Row Level Security.
- Data validation.
- Database migrations.
- Backup and recovery strategy.

## 7. AUTHENTICATION AND AUTHORIZATION

Implement:
- User registration.
- Login and logout.
- Password reset.
- Secure authentication.
- Protected routes.
- Role-based access control.

Roles:
- Admin
- User

Users must only access authorized data.

Admins can manage users and incidents.

## 8. GOOGLE GEMINI AI INTEGRATION

Use my provided Gemini API key.

Gemini must power:

### AI Crisis Analyzer
- Analyze crisis descriptions.
- Identify crisis categories.
- Generate summaries.
- Identify potential risks.

### Risk Assessment
Classify incidents:
- Low
- Medium
- High
- Critical

### AI Response Planner
- Generate prioritized safety recommendations.
- Suggest appropriate next steps.
- Recommend professional emergency assistance when needed.

### AI Chatbot
- Interactive crisis management assistant.
- Context-aware responses.
- Incident-related questions.
- Explain AI recommendations.

### AI Summarizer
- Summarize lengthy incident reports.
- Extract important information.

### AI API Optimization
- Use request limits.
- Handle Gemini quota errors.
- Avoid unnecessary duplicate requests.
- Implement timeout handling.
- Retry only appropriate transient failures.
- Use controlled concurrency.
- Validate AI-generated structured JSON.

Keep Gemini API key on the server only.

Never expose API keys in frontend JavaScript, public repositories or browser network responses.

## 9. REAL-TIME FUNCTIONALITY

Use Supabase Realtime where appropriate.

Implement:
- New incident notifications.
- Incident status updates.
- Dashboard updates.
- Admin activity notifications.

Show actual database events, not fabricated live activity.

## 10. APPLICATION MODULES

### Dashboard
- Total incidents.
- Critical incidents.
- Active incidents.
- Resolved incidents.
- Severity distribution.
- Recent incident reports.
- Analytics charts.

### Crisis Analyzer
- Crisis description input.
- Category selection.
- Gemini-powered analysis.
- Risk classification.
- AI-generated action plan.

### Incident Reporting
- Submit incidents.
- Add location.
- Select incident category.
- View submission status.
- Update permitted information.

### Incident Management
- Search.
- Filter.
- Sort.
- Pagination.
- Incident details.
- Status updates.

### AI Assistant
- Gemini-powered chatbot.
- Contextual conversations.
- Conversation history.

### Admin Dashboard
- User management.
- Incident management.
- Platform statistics.
- Activity monitoring.
- System health information.

### Analytics
- Incident trends.
- Severity statistics.
- Category distribution.
- Active versus resolved incidents.

## 11. SECURITY

Implement:
- Input sanitization.
- SQL injection protection.
- XSS protection.
- CSRF protection where applicable.
- Secure authentication.
- API rate limiting.
- Role-based permissions.
- Secure HTTP headers.
- Environment variable protection.
- Supabase RLS.
- Audit logging.
- Safe error messages.
- No sensitive information in logs.

## 12. MONITORING AND OBSERVABILITY

Implement:
- Backend health endpoint.
- Application error logging.
- API response-time monitoring.
- Request count monitoring.
- Database connection monitoring.
- Failed request tracking.
- Gemini API error tracking.
- Service availability monitoring.

Create a system health dashboard for administrators.

Never display fabricated monitoring metrics.

## 13. PROJECT ARCHITECTURE

Organize code professionally:

- app/
- components/
- services/
- lib/
- api/
- middleware/
- hooks/
- types/
- utils/
- database/
- config/
- tests/
- public/

Keep frontend, backend, AI services, database operations and infrastructure configuration separate.

## 14. TESTING

Implement:

### Unit Testing
Test individual functions and business logic.

### Integration Testing
Test:
- Authentication.
- API endpoints.
- Database operations.
- Gemini integration.

### End-to-End Testing
Test:
- Registration.
- Login.
- Incident submission.
- AI analysis.
- Dashboard.
- Admin operations.

### Load Testing
Use k6 to test:
- Concurrent users.
- API response times.
- Throughput.
- Error rates.
- Backend behavior under increasing traffic.

Identify bottlenecks and fix them.

Do not invent load-testing results. Clearly report the actual tested limits and environment.

## 15. DEPLOYMENT AND INFRASTRUCTURE

Prepare for deployment using:

- Vercel for Next.js application hosting.
- Supabase for PostgreSQL and authentication.
- Redis-compatible managed caching if required.
- Managed infrastructure scaling and load balancing where supported.

Include:
- Production environment configuration.
- Secure environment variables.
- Database migrations.
- Deployment instructions.
- Health checks.
- Rollback strategy.
- README.md.
- Architecture documentation.

If the selected hosting provider already handles load balancing internally, use its managed infrastructure instead of unnecessarily adding another proxy.

## 16. DEMO MODE

If credentials are unavailable:
- Provide clearly labelled demo mode.
- Use sample data.
- Clearly distinguish demo data from live data.
- Keep actual integrations ready for configuration.
- Never pretend simulated features are live.

## 17. FINAL ACCEPTANCE REQUIREMENTS

Before declaring the project complete:

1. Verify frontend-backend communication.
2. Verify database connectivity.
3. Verify registration and login.
4. Verify user permissions.
5. Verify Gemini API calls.
6. Verify incident creation and updates.
7. Verify caching and cache invalidation.
8. Verify API rate limiting.
9. Verify health checks.
10. Run automated tests.
11. Run load tests and document results.
12. Fix build errors and broken functionality.
13. Verify production deployment.

## FINAL INSTRUCTION

Build CrisisAI as a complete, scalable and secure full-stack AI application.

Prioritize real functionality, reliable backend architecture, database consistency, security and performance.

Do not simply generate a visually impressive dashboard.

Do not claim that the application supports thousands of concurrent users without actual load testing.

Deliver the working application, source code, database schema, deployment instructions, architecture documentation and test results.

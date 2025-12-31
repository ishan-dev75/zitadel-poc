# ZITADEL Authentication & Team Management Feature Outline

## Overall Flow

### 1. Authentication Flow

1. **Sign Up Page**

   - User enters: First Name, Last Name, Email, Password, Confirm Password
   - User accepts Terms and Conditions
   - Option to sign up with Google (via ZITADEL)
   - On submit → Register user with ZITADEL

2. **Email Verification**

   - After sign up, user is redirected to email verification page
   - User enters 6-digit verification code sent to their email
   - On successful verification → Redirect to onboarding

3. **Login Page**
   - User enters Email and Password
   - Option to login with Google (via ZITADEL)
   - On successful login → Check if user has completed onboarding
     - If not → Redirect to onboarding flow
     - If yes → Redirect to dashboard/home

### 2. Onboarding Flow (Post-Authentication)

1. **Tell Us a Bit About You**
   - Collect user profile information

2. **Create a Team**
   - User enters team name
   - Create team in backend

3. **Add Team Members**
   - User can invite team members by email
   - Support for up to 10 team members (free tier)
   - Option to skip for now

### 3. Post-Onboarding

- User lands on main dashboard/application
- Can manage team and team members from settings

---

## Required Files Structure

### Frontend Files

#### Authentication & Routing

- `Frontend/src/App.tsx` - Main app component with routing
- `Frontend/src/main.tsx` - Entry point with ZITADEL provider setup
- `Frontend/src/router/Routes.tsx` - Route definitions
- `Frontend/src/config/zitadel.config.ts` - ZITADEL configuration

#### Authentication Pages

- `Frontend/src/pages/auth/SignUp.tsx` - Sign up page with simple form
- `Frontend/src/pages/auth/Login.tsx` - Login page with simple form
- `Frontend/src/pages/auth/EmailVerification.tsx` - Email verification page with simple form

#### Onboarding Flow

- `Frontend/src/pages/onboarding/AboutYou.tsx` - User profile form
- `Frontend/src/pages/onboarding/CreateTeam.tsx` - Create team form
- `Frontend/src/pages/onboarding/AddTeamMembers.tsx` - Add team members form

#### Shared Components

- `Frontend/src/components/common/Button.tsx` - Simple button component
- `Frontend/src/components/common/Input.tsx` - Simple input component

#### Context & Hooks

- `Frontend/src/context/AuthContext.tsx` - Authentication context
- `Frontend/src/hooks/useAuth.ts` - Authentication hook
- `Frontend/src/hooks/useZitadel.ts` - ZITADEL integration hook
- `Frontend/src/hooks/useTeam.ts` - Team management hook

#### Services & API

- `Frontend/src/services/api.ts` - API client configuration
- `Frontend/src/services/auth.service.ts` - Authentication API calls
- `Frontend/src/services/team.service.ts` - Team API calls
- `Frontend/src/services/user.service.ts` - User API calls

#### Types

- `Frontend/src/types/auth.types.ts` - Authentication types
- `Frontend/src/types/team.types.ts` - Team and team member types
- `Frontend/src/types/user.types.ts` - User types

#### Utils

- `Frontend/src/utils/validation.ts` - Basic form validation utilities

---

### Backend Files

#### Main Application

- `Backend/src/index.ts` - Main server file (update existing)
- `Backend/src/config/database.ts` - Database configuration (if needed)
- `Backend/src/config/zitadel.config.ts` - ZITADEL backend configuration

#### Routes

- `Backend/src/routes/auth.routes.ts` - Authentication routes
- `Backend/src/routes/team.routes.ts` - Team management routes
- `Backend/src/routes/user.routes.ts` - User management routes
- `Backend/src/routes/index.ts` - Route aggregator

#### Controllers

- `Backend/src/controllers/auth.controller.ts` - Authentication logic
- `Backend/src/controllers/team.controller.ts` - Team management logic
- `Backend/src/controllers/user.controller.ts` - User management logic

#### Services

- `Backend/src/services/zitadel.service.ts` - ZITADEL integration service
- `Backend/src/services/team.service.ts` - Team business logic
- `Backend/src/services/user.service.ts` - User business logic

#### Middleware

- `Backend/src/middleware/auth.middleware.ts` - JWT/Token verification middleware
- `Backend/src/middleware/error.middleware.ts` - Error handling middleware
- `Backend/src/middleware/validation.middleware.ts` - Request validation

#### Models (if using database)

- `Backend/src/models/Team.model.ts` - Team data model
- `Backend/src/models/TeamMember.model.ts` - Team member data model
- `Backend/src/models/User.model.ts` - User data model

#### Types

- `Backend/src/types/auth.types.ts` - Authentication types
- `Backend/src/types/team.types.ts` - Team types
- `Backend/src/types/user.types.ts` - User types

#### Utils

- `Backend/src/utils/errors.ts` - Custom error classes
- `Backend/src/utils/validation.ts` - Validation utilities

#### Environment

- `Backend/.env.example` - Environment variables template

---

## Dependencies to Add

### Frontend

- `@zitadel/react` - ZITADEL React SDK
- `react-router-dom` - Routing
- `axios` or `fetch` - HTTP client

### Backend

- `@zitadel/node` - ZITADEL Node.js SDK
- `jsonwebtoken` - JWT handling
- `express-validator` - Request validation
- Database ORM (if storing teams/members):
  - `prisma` + `@prisma/client` OR
  - `mongoose` (MongoDB) OR
  - `typeorm` (PostgreSQL/MySQL)

---

## API Endpoints

### Authentication (handled by ZITADEL, but may need callbacks)

- `POST /api/auth/callback` - OAuth callback handler
- `POST /api/auth/verify-email` - Email verification (if custom handling needed)

### Teams

- `POST /api/teams` - Create a new team
- `GET /api/teams/:teamId` - Get team details
- `GET /api/teams/user/:userId` - Get user's teams
- `PUT /api/teams/:teamId` - Update team
- `DELETE /api/teams/:teamId` - Delete team

### Team Members

- `POST /api/teams/:teamId/members` - Add team member(s)
- `GET /api/teams/:teamId/members` - Get team members
- `DELETE /api/teams/:teamId/members/:memberId` - Remove team member
- `PUT /api/teams/:teamId/members/:memberId` - Update team member role


---

## Environment Variables

### Frontend

```
VITE_ZITADEL_ISSUER=https://your-instance.zitadel.cloud
VITE_ZITADEL_CLIENT_ID=your-client-id
VITE_API_URL=http://localhost:5000/api
```

### Backend

```
PORT=5000
ZITADEL_ISSUER=https://your-instance.zitadel.cloud
ZITADEL_CLIENT_ID=your-client-id
ZITADEL_CLIENT_SECRET=your-client-secret
DATABASE_URL=your-database-url (if using database)
JWT_SECRET=your-jwt-secret
```

---

## Key Implementation Notes

1. **ZITADEL Integration**

   - Use ZITADEL for authentication (OAuth 2.0 / OIDC)
   - Handle email verification through ZITADEL
   - Store ZITADEL user ID in backend for team associations

2. **Team Management**

   - Team creator becomes team owner/admin
   - Team members are associated via email invitations
   - Free tier: max 10 team members

3. **Onboarding Flow**

   - Simple sequential flow: About You → Create Team → Add Team Members
   - Allow users to skip adding team members
   - After completing all steps, redirect to main app

4. **Security**

   - All API endpoints (except auth) require valid JWT token
   - Verify user owns team before allowing team modifications
   - Validate team member limits

5. **UI/UX**
   - Simple, clean forms with basic styling
   - Basic form validation
   - Minimal UI focus - functionality over design

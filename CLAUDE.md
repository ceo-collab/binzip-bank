# CLAUDE.md - BinZip Bank Project Guide

## Project Overview

**BinZip Bank** is a financial/banking application repository. This document serves as a comprehensive guide for AI assistants and developers working on this codebase.

**Status**: New project - initial setup phase

## Repository Information

- **Repository**: ceo-collab/binzip-bank
- **Primary Language**: TBD (to be determined based on initial implementation)
- **Project Type**: Banking/Financial Application

## Project Structure

This project is currently in its initial setup phase. Below is the recommended structure for development:

```
binzip-bank/
├── src/                    # Source code
│   ├── api/               # API endpoints and routes
│   ├── models/            # Data models and schemas
│   ├── services/          # Business logic and services
│   ├── utils/             # Utility functions and helpers
│   ├── middleware/        # Custom middleware
│   └── config/            # Configuration files
├── tests/                 # Test files
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── docs/                  # Documentation
├── scripts/               # Build and deployment scripts
├── .github/               # GitHub workflows and templates
└── config/                # Environment-specific configurations
```

## Development Workflow

### Branch Strategy

1. **Main Branch**: `main` (or `master`) - production-ready code
2. **Development Branch**: `develop` - integration branch for features
3. **Feature Branches**: `claude/feature-name-sessionid` - individual features
4. **Hotfix Branches**: `hotfix/issue-description` - urgent production fixes

### Current Working Branch

All development should be done on: `claude/claude-md-mipoouusmoondd4d-01C6GGRFoDBjkyp9dp74ddTo`

### Git Workflow

1. **Create/Switch to Feature Branch**
   ```bash
   git checkout -b claude/feature-name-sessionid
   ```

2. **Make Changes and Commit**
   ```bash
   git add .
   git commit -m "feat: descriptive commit message"
   ```

3. **Push to Remote**
   ```bash
   git push -u origin claude/feature-name-sessionid
   ```

### Commit Message Convention

Follow conventional commits format:

- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks
- `perf:` - Performance improvements
- `style:` - Code style changes (formatting, etc.)

Example: `feat: add user authentication service`

## Key Conventions for AI Assistants

### Security First

This is a banking/financial application. Security is PARAMOUNT:

1. **Never commit sensitive data**:
   - API keys, secrets, passwords
   - Database credentials
   - Private keys or certificates
   - Personal identifiable information (PII)

2. **Security best practices**:
   - Always validate and sanitize user input
   - Implement proper authentication and authorization
   - Use parameterized queries to prevent SQL injection
   - Implement rate limiting on API endpoints
   - Use HTTPS for all communications
   - Follow OWASP Top 10 security guidelines
   - Implement proper error handling without exposing sensitive information

3. **Financial data handling**:
   - Use appropriate data types for currency (avoid floating-point)
   - Implement transaction isolation and atomicity
   - Maintain audit logs for all financial transactions
   - Implement proper data encryption at rest and in transit

### Code Quality Standards

1. **Write Clean Code**:
   - Follow DRY (Don't Repeat Yourself) principle
   - Keep functions small and focused
   - Use meaningful variable and function names
   - Comment complex logic, not obvious code

2. **Testing Requirements**:
   - Write unit tests for all business logic
   - Aim for >80% code coverage
   - Include integration tests for API endpoints
   - Test edge cases and error scenarios

3. **Error Handling**:
   - Always handle errors gracefully
   - Log errors with appropriate context
   - Return user-friendly error messages
   - Never expose stack traces to users

4. **Performance Considerations**:
   - Optimize database queries
   - Implement caching where appropriate
   - Use connection pooling for databases
   - Monitor and profile performance-critical sections

### Development Guidelines

1. **Before Making Changes**:
   - Always read existing code before modifying
   - Understand the current architecture
   - Check for existing similar implementations
   - Review related test files

2. **When Implementing Features**:
   - Start with a clear plan using TodoWrite tool
   - Break down complex tasks into smaller steps
   - Implement incrementally and test frequently
   - Update documentation as you go

3. **Code Review Checklist**:
   - [ ] Code follows project conventions
   - [ ] All tests pass
   - [ ] No security vulnerabilities introduced
   - [ ] Documentation updated
   - [ ] No sensitive data committed
   - [ ] Error handling implemented
   - [ ] Edge cases considered

### AI Assistant Workflow

When working on tasks:

1. **Analysis Phase**:
   - Use `TodoWrite` to plan tasks
   - Read relevant files before making changes
   - Understand the context and requirements

2. **Implementation Phase**:
   - Mark tasks as `in_progress` when starting
   - Implement changes incrementally
   - Test as you go
   - Mark tasks as `completed` immediately after finishing

3. **Verification Phase**:
   - Run tests to verify changes
   - Check for linting errors
   - Review security implications
   - Ensure documentation is updated

4. **Completion Phase**:
   - Commit changes with descriptive messages
   - Push to the designated branch
   - Create PR if required
   - Verify all todos are completed

## Technology Stack

To be determined based on project requirements. Recommended considerations:

### Backend Options
- **Node.js** with Express/NestJS
- **Python** with FastAPI/Django
- **Java** with Spring Boot
- **Go** for high-performance services

### Database Options
- **PostgreSQL** - Recommended for transactional integrity
- **MongoDB** - For flexible document storage
- **Redis** - For caching and session management

### Security & Authentication
- JWT for stateless authentication
- OAuth2 for third-party integrations
- bcrypt/argon2 for password hashing
- Rate limiting with express-rate-limit or similar

### Testing Frameworks
- Jest (JavaScript/TypeScript)
- pytest (Python)
- JUnit (Java)
- Go testing package (Go)

## Environment Variables

All sensitive configuration should be stored in environment variables:

```bash
# Database
DATABASE_URL=
DATABASE_HOST=
DATABASE_PORT=
DATABASE_NAME=
DATABASE_USER=
DATABASE_PASSWORD=

# API Configuration
API_PORT=
API_HOST=
API_VERSION=

# Security
JWT_SECRET=
JWT_EXPIRATION=
ENCRYPTION_KEY=

# External Services
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASSWORD=

# Feature Flags
ENABLE_2FA=
ENABLE_EMAIL_VERIFICATION=
```

## File Naming Conventions

- **Source Files**:
  - JavaScript/TypeScript: `camelCase.ts` or `kebab-case.ts`
  - Python: `snake_case.py`
  - Java: `PascalCase.java`

- **Test Files**: Match source file name with `.test` or `.spec` suffix
  - `userService.test.ts`
  - `test_user_service.py`

- **Configuration Files**: `kebab-case.config.js`

## Common Commands

To be defined based on chosen technology stack. Example for Node.js:

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Run tests
npm test

# Run linting
npm run lint

# Build for production
npm run build

# Run production server
npm start
```

## Troubleshooting

### Common Issues

1. **Dependency Issues**:
   - Clear node_modules and reinstall: `rm -rf node_modules && npm install`
   - Check for version conflicts in package.json

2. **Database Connection Issues**:
   - Verify environment variables are set
   - Check database service is running
   - Verify network connectivity

3. **Test Failures**:
   - Run tests in isolation to identify specific failures
   - Check for race conditions in async tests
   - Verify test database is properly seeded

## Additional Resources

### Financial Application Best Practices

1. **Regulatory Compliance**:
   - Understand and implement PCI DSS requirements
   - Follow KYC (Know Your Customer) guidelines
   - Implement AML (Anti-Money Laundering) checks
   - Maintain compliance with local financial regulations

2. **Data Privacy**:
   - Comply with GDPR, CCPA, and other privacy laws
   - Implement data retention policies
   - Provide mechanisms for data export and deletion
   - Encrypt sensitive personal information

3. **Audit Trail**:
   - Log all financial transactions with timestamps
   - Maintain immutable audit logs
   - Track user actions and system events
   - Implement log retention policies

## API Design Guidelines

When designing APIs for this banking application:

1. **RESTful Principles**:
   - Use proper HTTP methods (GET, POST, PUT, DELETE, PATCH)
   - Use appropriate status codes
   - Version your APIs (e.g., `/api/v1/`)
   - Use meaningful endpoint names

2. **Security**:
   - Require authentication for all sensitive endpoints
   - Implement role-based access control (RBAC)
   - Use CORS appropriately
   - Implement request validation

3. **Response Format**:
   ```json
   {
     "success": true,
     "data": {},
     "message": "Operation successful",
     "timestamp": "2025-12-03T07:30:00Z"
   }
   ```

4. **Error Format**:
   ```json
   {
     "success": false,
     "error": {
       "code": "ERR_INVALID_INPUT",
       "message": "Invalid account number provided",
       "field": "accountNumber"
     },
     "timestamp": "2025-12-03T07:30:00Z"
   }
   ```

## Database Design Principles

1. **Normalization**: Use appropriate normal forms (3NF minimum)
2. **Indexing**: Index frequently queried columns
3. **Transactions**: Use transactions for financial operations
4. **Constraints**: Implement proper foreign keys and constraints
5. **Migrations**: Version control all schema changes

## Monitoring and Logging

1. **Application Logging**:
   - Use structured logging (JSON format)
   - Include correlation IDs for request tracking
   - Log levels: ERROR, WARN, INFO, DEBUG
   - Never log sensitive data (passwords, tokens, etc.)

2. **Performance Monitoring**:
   - Track API response times
   - Monitor database query performance
   - Set up alerts for anomalies
   - Track error rates and patterns

3. **Security Monitoring**:
   - Log authentication attempts
   - Track failed authorization attempts
   - Monitor for suspicious patterns
   - Alert on security events

## Contact and Support

For questions or issues:
- Create an issue in the GitHub repository
- Tag issues appropriately (bug, feature, security, etc.)
- Provide detailed reproduction steps for bugs

## Version History

- **v1.0.0** (2025-12-03): Initial CLAUDE.md creation for new repository

## Notes for Future Updates

As the codebase evolves:
1. Update technology stack section with actual choices
2. Add specific setup instructions
3. Document actual project structure
4. Include team-specific conventions
5. Add examples from the actual codebase
6. Update troubleshooting with real issues encountered

---

**Last Updated**: 2025-12-03
**Document Version**: 1.0.0
**Maintained By**: AI Assistants and Development Team

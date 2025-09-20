# Security Guidelines

## 🔒 Security Checklist

### Before Committing Code

- [ ] No `.env` files committed (only `.env.example` allowed)
- [ ] No hardcoded secrets, passwords, or API keys
- [ ] No real email addresses or personal information in examples
- [ ] All example credentials use placeholder values
- [ ] Sensitive configuration uses environment variables

### Before Deploying

- [ ] Generate strong, unique JWT secrets (32+ characters)
- [ ] Set `NODE_ENV=production`
- [ ] Configure proper CORS origins (no wildcards)
- [ ] Use secure database connections with authentication
- [ ] Set up proper SSL/TLS certificates
- [ ] Configure rate limiting and security headers

### Environment Variables Security

#### Required for Backend
```env
# Generate using: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
JWT_SECRET=your_generated_secret_here
JWT_REFRESH_SECRET=your_generated_refresh_secret_here

# Use secure database connection
MONGODB_URI=mongodb://username:password@host:port/database

# Set to your actual frontend domain
FRONTEND_URL=https://yourdomain.com
```

#### Required for Frontend
```env
# Set to your actual backend API URL
NEXT_PUBLIC_API_URL=https://api.yourdomain.com/api
```

## 🚨 Never Commit

- `.env` files (except `.env.example`)
- `node_modules/`
- Build artifacts (`dist/`, `build/`, `.next/`)
- Log files (`*.log`)
- User uploads (`uploads/`)
- IDE configuration (`.vscode/`, `.idea/`)
- OS files (`.DS_Store`, `Thumbs.db`)

## 🛡️ Security Best Practices

### Password Security
- Use bcrypt with salt rounds ≥ 12
- Enforce strong password requirements
- Implement account lockout after failed attempts

### JWT Security
- Use strong, random secrets (32+ characters)
- Set appropriate expiration times
- Implement token refresh mechanism
- Store tokens securely (httpOnly cookies preferred)

### Database Security
- Use connection authentication
- Implement input validation and sanitization
- Use parameterized queries to prevent injection
- Limit database user permissions

### API Security
- Implement rate limiting
- Use HTTPS in production
- Validate all input data
- Implement proper error handling (no sensitive data in errors)
- Use CORS with specific origins

## 🔍 Security Audit Commands

```bash
# Check for potential secrets in code
grep -r "password\|secret\|key" --include="*.js" --include="*.ts" .

# Check for committed .env files
find . -name ".env" -not -path "./node_modules/*"

# Check for hardcoded URLs or IPs
grep -r "http://\|https://\|[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}" --include="*.js" --include="*.ts" .
```

## 📞 Reporting Security Issues

If you discover a security vulnerability, please:

1. **Do not** open a public issue
2. Email security concerns to: [security_contact_email]
3. Include detailed information about the vulnerability
4. Allow time for the issue to be addressed before public disclosure

## 🔄 Regular Security Maintenance

- [ ] Regularly update dependencies (`npm audit`)
- [ ] Review and rotate secrets periodically
- [ ] Monitor for security advisories
- [ ] Conduct periodic security reviews
- [ ] Keep documentation updated with security practices
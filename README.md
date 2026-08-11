# Zam Insight - Production Deployment Final Checklist

## ✅ PRE-DEPLOYMENT (Week Before)

### Code & Build
- [ ] All tests pass: `npm test`
- [ ] Linting passes: `npm run lint`
- [ ] No security vulnerabilities: `npm audit`
- [ ] Frontend builds without errors: `npm run build`
- [ ] Vite stylesheet path fixed (src/main.jsx)
- [ ] Build size reviewed (< 2 MB gzipped)
- [ ] Sourcemaps disabled in production build
- [ ] Environment variables documented in `.env.example`
- [ ] .nvmrc specifies Node 18.17.0

### Documentation
- [ ] README updated with deployment instructions
- [ ] API documentation generated (Swagger at `/api-docs`)
- [ ] Database schema documented
- [ ] Runbook created for common issues
- [ ] Architecture diagram created

---

## ✅ INFRASTRUCTURE (3-5 Days Before)

### Database
- [ ] PostgreSQL production instance provisioned
- [ ] Initial schema applied: `npm run migrate:up`
- [ ] Admin account created: `npm run admin:init`
- [ ] Backups automated (daily or more frequent)
- [ ] Backup restoration tested
- [ ] Connection pooling configured
- [ ] Max connections set appropriately
- [ ] Slow query logging enabled

### Caching
- [ ] Redis cluster provisioned (or single instance)
- [ ] Redis password configured
- [ ] Redis persistence enabled (RDB or AOF)
- [ ] Redis memory limits set
- [ ] Cache key prefix configured

### Storage
- [ ] Cloudflare R2 bucket created
- [ ] R2 credentials configured in `.env`
- [ ] CDN distribution enabled
- [ ] Upload limits enforced
- [ ] Cleanup policy for old files set

### Monitoring & Logging
- [ ] Sentry project created and configured
- [ ] Log aggregation service (DataDog, ELK, Loggly)
- [ ] Uptime monitoring active
- [ ] Alerts configured for:
  - [ ] Server down
  - [ ] High error rate (> 5%)
  - [ ] High response times (> 2 sec)
  - [ ] Database connection failures
  - [ ] Disk space < 10%
- [ ] Dashboard created

---

## ✅ SECURITY (3-5 Days Before)

### Secrets Management
- [ ] `.env` file created with all production values
- [ ] `.env` file added to `.gitignore`
- [ ] Secrets manager configured (AWS Secrets, Vault, etc.)
- [ ] All passwords rotated and strong (16+ characters)
- [ ] API keys verified with providers
- [ ] Database password complexity verified

### HTTPS & TLS
- [ ] SSL certificate provisioned (auto-renew enabled)
- [ ] HTTPS enforced (HTTP → HTTPS redirect)
- [ ] HSTS header enabled
- [ ] TLS 1.2+ required
- [ ] Cipher suite hardened

### Application Security
- [ ] JWT secrets rotated
- [ ] Session secrets rotated
- [ ] CORS properly configured (frontend URL only)
- [ ] CSRF tokens enabled
- [ ] XSS protection headers set
- [ ] SQL injection prevention verified
- [ ] Input sanitization implemented

### Rate Limiting
- [ ] `express-rate-limit` installed and configured
- [ ] Auth endpoints: 5 attempts/hour per IP
- [ ] Login: 10 attempts/15min
- [ ] Games: 10/minute per user
- [ ] Withdrawals: 1/day per user
- [ ] Social: 30/hour per user
- [ ] General API: 100/15min per IP
- [ ] Rate limit responses tested

### Game Anti-Cheat
- [ ] Server-side session nonces implemented
- [ ] Client cannot submit arbitrary scores
- [ ] Daily reward caps enforced (1000 ZamPoints)
- [ ] Score anomaly detection active
- [ ] Game replay prevention working

### Withdrawal Security
- [ ] ZamPoints reserved immediately
- [ ] Funds returned on rejection
- [ ] Double-spending impossible (transaction locks)
- [ ] Admin approval required
- [ ] Payment provider webhooks validated
- [ ] Chargeback handling in place

---

## ✅ DEPLOYMENT (1-2 Days Before)

### Docker & Containerization
- [ ] Dockerfile built and tested
- [ ] `docker-compose.yml` configured
- [ ] Multi-stage build optimized
- [ ] Image size reviewed
- [ ] Health checks configured
- [ ] Container logs redirected

### CI/CD Pipeline
- [ ] GitHub Actions workflow created (`.github/workflows/`)
- [ ] Automated testing on PR
- [ ] Automated build on push to main
- [ ] Automated deployment to production
- [ ] Deployment rollback plan in place
- [ ] Slack/Discord notifications configured

### Database Migration
- [ ] Migration scripts created (`server/migrations/`)
- [ ] SQLite → PostgreSQL migration tested (if needed)
- [ ] Migration rollback procedure documented
- [ ] `npm run migrate:up` tested locally

### DNS & Domain
- [ ] Domain registered
- [ ] DNS records configured
- [ ] TTL set to 3600 or lower
- [ ] SSL certificate provisioned
- [ ] Domain points to load balancer/server

---

## ✅ FEATURES & CONTENT (2-3 Days Before)

### Admin Setup
- [ ] Admin account created and password changed
- [ ] Admin dashboard accessible
- [ ] Admin can approve withdrawals
- [ ] Audit logging working

### Legal Pages
- [ ] Terms of Service published
- [ ] Privacy Policy published
- [ ] ZamPoints Rewards Rules published
- [ ] Content Policy published
- [ ] All links in footer
- [ ] Acceptance flow on first login

### News Feed
- [ ] Zambia news sources configured
- [ ] Africa feed separate from Zambia
- [ ] International news working
- [ ] News update schedule set

### Games
- [ ] Sample games loaded
- [ ] Anti-cheat verification working
- [ ] Leaderboard calculating correctly
- [ ] Daily play limits enforced

### Surveys
- [ ] Sample surveys created
- [ ] Survey responses storing correctly
- [ ] Reward calculation verified

### Withdrawals
- [ ] Sandbox payment testing complete
- [ ] Airtel Money sandbox working
- [ ] Stripe/Flutterwave sandbox working
- [ ] Admin approval workflow tested

---

## ✅ TESTING (1-2 Days Before)

### Functional Testing
- [ ] User registration → login → profile
- [ ] News feed loads correctly
- [ ] Games start and score submits
- [ ] Surveys display and submit
- [ ] Social features working
- [ ] Withdrawals: request → approval → payout
- [ ] Leaderboard updates
- [ ] Notifications send

### Security Testing
- [ ] SQL injection attempts blocked
- [ ] XSS attempts blocked
- [ ] CSRF tokens validated
- [ ] Unauthorized access denied
- [ ] Rate limits enforced
- [ ] Game session nonce validation
- [ ] Payment webhook signature validation

### Performance Testing
- [ ] Page load < 3 sec (throttled)
- [ ] API response < 500ms (p95)
- [ ] Concurrent users: 100+ supported
- [ ] Database queries optimized
- [ ] Static assets cached and compressed

### Browser/Device Testing
- [ ] Chrome, Firefox, Safari, Edge (latest)
- [ ] iOS Safari & Android Chrome (mobile)
- [ ] iPad & Android tablet (tablet)
- [ ] Responsive design verified
- [ ] Touch interactions working

### Load Testing
- [ ] 100 concurrent users simulation
- [ ] Server metrics under load:
  - [ ] CPU < 80%
  - [ ] Memory < 85%
  - [ ] Response times < 1 sec p95
- [ ] Bottlenecks identified and fixed

---

## ✅ FINAL CHECKS (Day Before)

### Backup & Recovery
- [ ] Full database backup created
- [ ] Backup verified (can restore)
- [ ] Code repository backed up
- [ ] Disaster recovery plan documented

### Monitoring Dashboard
- [ ] All dashboards accessible
- [ ] Alerts configured and tested
- [ ] Slack/email notifications working
- [ ] On-call schedule established

### Documentation
- [ ] Runbook for common issues
- [ ] Escalation contacts listed
- [ ] Incident response plan reviewed
- [ ] Post-mortem template ready

### Team Readiness
- [ ] Team trained on deployment
- [ ] Runbooks distributed
- [ ] Communication channels open
- [ ] Launch window confirmed

---

## ✅ GO LIVE (Deployment Day)

### Pre-Launch (2 hours before)
- [ ] Staging environment final smoke test
- [ ] Production environment health check
- [ ] Fresh database backup
- [ ] Team on standby
- [ ] Communication channel open

### Launch (Go)
- [ ] Code deployed
- [ ] Database migrations: `npm run migrate:up`
- [ ] Admin account created: `npm run admin:init`
- [ ] Health checks passing
- [ ] Frontend loads
- [ ] User registration working
- [ ] Login working
- [ ] News feed loads
- [ ] Games functional

### Post-Launch Monitoring (First 2 hours)
- [ ] Error rate < 1%
- [ ] Response times normal
- [ ] No database errors
- [ ] No payment provider errors
- [ ] Real user traffic flowing
- [ ] Metrics healthy

### Rollback Readiness
- [ ] Previous version tagged
- [ ] Rollback procedure ready
- [ ] Database rollback procedure ready
- [ ] Rollback tested and documented

---

## ✅ FIRST WEEK (Days 1–7)

### Monitoring
- [ ] 24/7 monitoring active
- [ ] Alert responses < 30 minutes
- [ ] Critical bugs fixed immediately
- [ ] Performance baseline established

### User Communication
- [ ] Launch announcement posted
- [ ] Support team aware of known issues
- [ ] User feedback channels open

### Analytics
- [ ] User signups tracked
- [ ] Payments logging correctly
- [ ] Error rates trending down
- [ ] Performance metrics stable

### Bug Fixes & Tuning
- [ ] Critical bugs patched
- [ ] Database indices optimized
- [ ] Caching tuned
- [ ] CDN settings optimized
- [ ] Slow queries fixed

---

## ✅ SIGN-OFF

**Engineering Lead:** ________________ **Date:** ______
**Product Lead:** ________________ **Date:** ______
**DevOps:** ________________ **Date:** ______
**QA Lead:** ________________ **Date:** ______

---

## Deployment Timeline

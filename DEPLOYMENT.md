# Griffin Coffee - Deployment & Security Guide

## 🔒 Security Updates

### Latest Security Patches Applied:
- ✅ **TanStack Start**: Updated to `1.168.60` (from 1.168.32)
- ✅ **TanStack Router Plugin**: Updated to `1.169.39` (from 1.168.23)
- ✅ **TanStack React Router**: Updated to `1.171.0` (from 1.170.18)
- **CVE Fixed**: CVE-2026-102989 (XSS Vulnerability)

### Deprecation Notices Addressed:
- ✅ Removed `cache-dir` from npm config
- ⚠️ Recharts 2.15.4 deprecated - Consider upgrading to v3 when ready
- ⚠️ tsconfck 3.1.6 unmaintained - Monitor for updates

## 🚀 Deployment Steps

### Prerequisites:
```bash
# Using npm (recommended after security updates)
npm install

# Or using bun
bun install
```

### Build for Production:
```bash
npm run build
# OR
bun build
```

### Environment Setup:
Create `.env.production`:
```
VITE_API_URL=https://griffin.coffee
NODE_ENV=production
```

### Local Testing:
```bash
npm run preview
```

## 📋 Pre-deployment Checklist:

- [ ] All npm packages updated and installed
- [ ] Build runs successfully: `npm run build`
- [ ] No TypeScript errors: Check compilation
- [ ] Lint passes: `npm run lint`
- [ ] SEO files present:
  - [ ] `public/sitemap.xml`
  - [ ] `public/robots.txt`
  - [ ] `public/manifest.json`
  - [ ] `public/.htaccess` (if Apache)
- [ ] Environment variables set
- [ ] Security headers configured
- [ ] SSL/TLS enabled
- [ ] CORS configured properly
- [ ] Database connections tested
- [ ] Monitoring set up (optional)

## 🔐 Security Configurations

### Headers to Verify:
```
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: default-src 'self'
```

### File Protections:
- API keys should be environment variables
- Sensitive data should not be in git
- `.env` files should be in `.gitignore`

## 📊 Performance Monitoring

Monitor these metrics:
- Page Load Time (target: <2.5s)
- Core Web Vitals (LCP, FID, CLS)
- SEO rankings for target keywords
- User engagement metrics

## 🔄 Deployment Platforms

### Vercel (Recommended):
```bash
# Automatic deployment on git push
# No special config needed beyond package.json updates
```

### Cloudflare Pages:
```bash
# Build command: npm run build
# Output directory: dist
```

### AWS Amplify:
```bash
# Build command: npm run build
# Start command: npm run preview
```

### Self-hosted (Node.js):
```bash
# Start server
NODE_ENV=production npm run preview
```

## 🐛 Troubleshooting

### npm install fails:
```bash
# Clear npm cache
npm cache clean --force

# Remove lock files
rm package-lock.json

# Reinstall
npm install
```

### Build fails:
```bash
# Check TypeScript
npx tsc --noEmit

# Check for missing dependencies
npm list --depth=0
```

### Performance issues:
- Check Core Web Vitals in PageSpeed Insights
- Analyze bundle size: `npm run build` and check `dist` folder
- Review images optimization in `/src/assets`
- Check animation performance (reduce if needed)

## 📝 Version History

- **v1.0.0** (2026-12-25)
  - Initial production release
  - Security patches applied
  - Full SEO implementation
  - Performance optimizations

## 📞 Support & Updates

- Monitor GitHub for security advisories
- Check npm audit regularly: `npm audit`
- Subscribe to TanStack updates
- Review Tailwind CSS updates quarterly

## 🎯 Next Steps

1. Deploy to production
2. Monitor for issues
3. Set up analytics (Google Analytics, Vercel Analytics)
4. Plan roadmap updates:
   - Upgrade Recharts to v3
   - Add blog section
   - Add online ordering
   - Add loyalty program

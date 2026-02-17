# REPROGRAM Website

Single-page landing site for REPROGRAM framework launch.

## Features

- **Hero Section**: Value proposition + CTA
- **Problem Section**: 3-card grid showing pain points
- **Solution Section**: 8 elements of REPROGRAM framework
- **Pricing Section**: $47 complete framework offer
- **Email Capture**: Waitlist signup form
- **Responsive Design**: Mobile-first, works on all devices

## Tech Stack

- Pure HTML/CSS/JavaScript (no dependencies)
- Static site (can host anywhere)
- Gradient color scheme (#667eea to #764ba2)
- Smooth scroll navigation

## Deployment Options

### Option 1: GitHub Pages (Free, Recommended)
```bash
# Create GitHub repo
gh repo create reprogram-website --public --source=. --remote=origin

# Push and enable Pages
git push -u origin main
gh repo edit --enable-pages --pages-branch main
```

### Option 2: Netlify Drop
1. Go to https://app.netlify.com/drop
2. Drag and drop the `reprogram-website/` folder
3. Get instant live URL

### Option 3: Vercel
```bash
npm install -g vercel
cd reprogram-website
vercel
```

## To-Do (Future Enhancements)

- [ ] Connect email form to actual backend (ConvertKit, Mailchimp, or custom)
- [ ] Add Google Analytics / tracking
- [ ] A/B test different hero copy
- [ ] Add testimonials section (when available)
- [ ] Add FAQ section
- [ ] Custom domain (reprogram.io or similar)
- [ ] Social proof elements
- [ ] Payment integration (Stripe/Gumroad when ready to sell)

## Design Philosophy

- **Minimal friction**: One page, clear path to action
- **No guru model**: Framework-focused, not personality-focused
- **Clean aesthetics**: Professional but not corporate
- **Clear value prop**: Transformation without force

## Launch Checklist

- [x] Create landing page
- [ ] Deploy to live URL
- [ ] Set up email capture backend
- [ ] Test on mobile devices
- [ ] Run through accessibility checker
- [ ] Get G's feedback on copy alignment with SOUL.md principles
- [ ] Connect to payment processor (when ready)
- [ ] Announce launch

---

**Built:** February 17, 2026, 12:35 AM PST  
**Status:** MVP complete, ready for deployment

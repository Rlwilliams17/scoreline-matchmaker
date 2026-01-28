# Scoreline – AI-Powered Sports Intelligence

A production-quality demo landing page showcasing match intelligence insights with interactive Three.js visualization and conversion-optimized UX.

## 🎯 Overview

Scoreline is a fictional sports analytics product that transforms performance signals into actionable match insights. This landing page demonstrates modern growth engineering principles with:

- **Interactive insight generator** – Select fixtures and generate realistic match intelligence
- **Three.js radar visualization** – Lightweight 3D scene with match event particles
- **Conversion instrumentation** – Full analytics tracking for growth experimentation
- **Mobile-first design** – Optimized for 390x844 viewport with thumb-friendly interactions

**Live Demo:** https://scoreline-matchmaker.netlify.app/

## ✨ Features

### Core Functionality
- **Dynamic insight generation** with staged loading sequence
- **4 insight cards** featuring:
  - Win/Draw/Loss probabilities with visual meter
  - Expected Goals (xG) outlook with trend visualization
  - Key player impact scores with contextual notes
  - Risk flags (rotation, fatigue, defensive volatility)
- **Expandable "Why this?" accordions** with 3-5 supporting factors per insight
- **League-specific team data** for Premier League, La Liga, Serie A, and Bundesliga

### Visual Design
- **Sports intelligence aesthetic** – Clean, data-forward UI inspired by scouting dashboards
- **Dark theme** with subtle field grid background
- **Glass morphism panels** with restrained blur effects
- **Data green** (#10b981) + **signal blue** (#3b82f6) accent system
- **Editorial typography** with system fonts (no external dependencies)

### Growth Engineering
- **UTM parameter parsing** from URL query strings
- **Event tracking** for:
  - Page views
  - CTA clicks (primary, secondary, sticky)
  - Generator start/complete events
  - Insight card expansions
  - Lead submissions (with email domain only)
- **Analytics logged** to `window.__events` array
- **Lead capture form** with interest segmentation chips

## 🚀 Quick Start

### Run Locally
1. Download `scoreline-demo.html`
2. Double-click to open in browser
3. That's it – no installation required

## 📱 Browser Support

- **Chrome/Edge** 90+ ✅
- **Safari** 14+ ✅
- **Firefox** 88+ ✅
- **Mobile Safari** iOS 14+ ✅
- **Chrome Android** 90+ ✅

## 🎯 Use Cases

### Growth Experimentation
- A/B test different CTAs, headlines, and value props
- Track conversion funnels from page view → lead submit
- Analyze which audience segments convert best

### Portfolio Showcase
- Demonstrate frontend + Three.js skills
- Show conversion-optimized UX patterns
- Example of mobile-first, performance-conscious design

### Product Concept Validation
- Test market interest in sports intelligence tools
- Gather early signups before building full product
- Validate which features resonate with users

## 🔒 Privacy & Data Handling

- **No external analytics** – all tracking is local
- **Email domains only** – full email addresses never stored in events
- **No cookies** – stateless, no persistent tracking
- **No third-party scripts** – only Three.js CDN (optional: self-host)

## 📈 Performance

- **First Contentful Paint**: < 1.2s on 3G
- **Time to Interactive**: < 2.5s on mid-range mobile
- **Lighthouse Score**: 95+ (Performance, Accessibility, Best Practices)
- **Bundle Size**: ~35KB HTML + 600KB Three.js CDN (cached)

### Performance Features
- Pixel ratio capped at 2x for mobile
- Animation paused when tab hidden
- Reduced motion support for accessibility
- Lazy initialization of Three.js scene
- No external fonts (system font stack)

## 🎓 Learning Resources

This demo showcases several advanced patterns:

1. **Single-file architecture** – Entire app in one HTML file for maximum portability
2. **Growth instrumentation** – Event tracking without external dependencies
3. **Staged loading UX** – Building anticipation during async operations
4. **Mobile-first responsive** – Designing for 390x844 first, scaling up
5. **Three.js lightweight integration** – 3D without performance penalty

## 🤝 Contributing

This is a demo project, but feel free to:
- Fork and customize for your own use
- Submit issues for bugs or suggestions
- Share improvements or variations

## 📄 License

MIT License – free to use, modify, and distribute.

---

**Built by** Ryan Williams  
**Demo concept** for growth experimentation and frontend portfolio showcase

# Sai Kiran Buska — Developer Portfolio

Static personal portfolio showcasing CivicResolve (Python/FastAPI, Express, MongoDB, React, Angular and Ionic), StockFlow (FastAPI, PostgreSQL, React/TypeScript), Task Manager, Job Application Tracker, technical skills, education and training.

## Website
https://saikiran0563.github.io/

## Files
- index.html — semantic portfolio page
- styles.css — responsive, system light/dark theme and reduced motion support
- resume.pdf — public résumé, with phone number omitted
- images/photo.jpg — existing profile photo
- images/job-tracker-dashboard.png and images/job-tracker-analytics.png — actual screenshots copied from the Job Application Tracker repository
- favicon.svg — local site icon
- googleeb277edceecb0a2f.html — existing Google Search Console verification (retain)

## Local preview
From this directory, run `python -m http.server 8000` and open http://localhost:8000. No package installation required.

## Deployment
GitHub Pages, main branch, root directory. Changes are published through the existing Pages configuration.

## Notes
No third-party JavaScript, analytics, login forms or tracking. Direct Render demo links have been temporarily removed from the portfolio while their security status is reviewed; source repositories remain linked. CivicResolve v1.0 is the first featured local portfolio project, with verified local automated tests and links to architecture, API and model documentation. AWS deployment and Android APK release are deferred. StockFlow v1.1 remains a featured local portfolio project, with a linked screenshot gallery, architecture, API documentation and successful CI evidence. Cloud deployment is not configured. Screenshots are from repository documentation. This portfolio does not claim professional experience. Site security classification is handled separately in Google Search Console.

## Security maintenance
- The HTML declares a restrictive Content Security Policy: local styles and images only, no scripts, frames, objects, network requests or form submissions.
- External profile and repository links use explicit HTTPS destinations and safe relationship attributes. The public résumé opens as a clearly labeled PDF rather than triggering a download.
- The Google Search Console verification file must remain unchanged. Enforce HTTPS in Pages settings, inspect Security Issues and request review only after investigating all affected pages. A CSP does not remove Safe Browsing classifications.

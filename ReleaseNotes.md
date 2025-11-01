#  Release Notes – Batsha IT Solutions Mobile App

This document records each sprint’s completed user stories, new features, and bug fixes.  
All releases comply with the Definition of Done (DoD) and were reviewed by the Product Owner.

##  Sprint 1 – Setup & Architecture (1 – 21 Jul 2025)
**Goal:** Establish project structure, CI/CD, and core authentication.

###  Features Delivered
- Implemented Firebase Authentication (US-01)  
- Built secure Admin login screen (Director role)  
- Developed “Add Product/Service” functionality (US-02)  
- Configured Firestore database and data models  
- Created initial GitHub Actions CI pipeline  

###  Fixes / Improvements
- Adjusted Android Manifest to handle Firebase permissions  
- Improved error handling on login screen  

##  Sprint 2 – Customer Browsing & Pricing (22 Jul – 11 Aug 2025)
**Goal:** Enable customers to browse and view product pricing.

### Features Delivered
- Product list & detail screens (US-04)  
- Search and filter functionality  
- Financial Manager price review screen (US-05)  
- Image upload via Firebase Storage  
- Data validation for pricing fields  

###  Fixes / Improvements
- Resolved layout scaling on small devices  
- Fixed Firestore query latency by adding index  

##  Sprint 3 – Engagement & Analytics (12 Aug – 1 Sep 2025)
**Goal:** Strengthen user interaction and collect analytics data.

###  Features Delivered
- Implemented Customer Contact Form (US-07)  
- Added Marketing Survey form (US-06)  
- Integrated Firebase Analytics events for user actions  
- Enhanced UI flow and theme consistency  

### Fixes / Improvements
- Fixed survey form submission validation  
- Optimised image loading speed on product detail page  

## Sprint 4 – QA / Security / Final Release (2 Sep – 22 Oct 2025)
**Goal:** Final polish, security enhancements, and client handover.

###  Features Delivered
- Offline mode with cached data (US-10)  
- Implemented Firestore security rules and validation (US-09)  
- Conducted final integration and regression testing  
- Updated UI for accessibility contrast & labels  
- Prepared release build and documentation  

###  Fixes / Improvements
- Resolved minor navigation bugs post-testing  
- Adjusted Firebase indexes for query performance  
- Final clean-up of deprecated functions
- 
## Release Version
**App Version:** v1.0 (Stable Release)  
**Build Date:** 22 October 2025  
**Delivered To:** Sylvia Madisha (Batsha IT Solutions – Product Owner)

##  Next Steps / Recommendations
- Add notifications for new products via Firebase Messaging  
- Develop admin dashboard analytics charts  
- Extend survey feature for customer feedback analysis  


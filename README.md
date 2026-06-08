# Xave — Full-Stack Q-Commerce Platform

A complete quick-commerce ecosystem built solo 
from database schema to Google Play Store deployment.

## Live App
Customer app is live on Google Play Store:
https://play.google.com/store/apps/details?id=xave.app

## Screenshots

### Customer App
![Customer App](./screenshots/customer_img.png)

### Vendor & Delivery App  
![Vendor App](./screenshots/del_vend_img.png)

### Full Platform Overview
![Platform](./screenshots/thumbnail_1.png)

## What Was Built

### 1. Customer App (Live on Play Store)
- Location-based product browsing — shows products 
  from vendors within delivery radius
- Google Maps integration for address selection 
  and live location detection
- Category filtering, product search, cart and checkout
- Real-time order tracking — pending, assigned, 
  out for delivery, delivered
- Google OAuth login
- Push notifications at every order stage
- Order history and user profile

### 2. Vendor & Delivery Agent App (Role-Based)
- Single app, two dashboards based on login role
- Vendors: manage products, pricing, stock, 
  shop open/close status and delivery radius
- Delivery agents: receive push notification on 
  order assignment with full order and customer details
- Google Maps navigation to customer delivery address
- Delivery agents update order status in real time
- Cash on delivery payment flow

### 3. Admin App + Web Panel
- Push notification on every new order
- Manual order assignment to nearby delivery agents
- Vendor and product management
- Order monitoring with real-time updates
- Product approval system
- Filter and search across all data

## Tech Stack

| Layer | Technology |
|-------|------------|
| Mobile | Expo React Native (JavaScript) |
| Web Panel | React JS |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth + Google OAuth |
| Realtime | Supabase Realtime |
| Storage | Supabase Storage |
| Push Notifications | Firebase FCM + Expo Notifications |
| Maps | Google Maps API |
| Architecture | Multi-tenant, Role-Based Access Control |

## Key Technical Highlights
- Row Level Security (RLS) policies for all 4 user roles
- PostGIS location-based vendor filtering using ST_DWithin
- Realtime order status sync across all apps simultaneously
- Deep link and push notification handling in Expo
- Multi-role auth flow with separate dashboards per role
- Database triggers and constraints for order lifecycle

## Architecture
- 3 mobile apps sharing one Supabase backend
- Role-based access: customer, vendor, 
  delivery agent, admin
- Realtime subscriptions for live order updates
- Separate RLS policies per role ensuring 
  data security across all user types

## Developer
Selva Jijin — Full-Stack React Native Developer  
Chennai, India  
linkedin.com/in/selvajijin  
github.com/jijin13

# APEX ROBOTICS — Full-Stack Manufacturing & Quotation Platform

A futuristic, responsive robotics manufacturing website featuring:
- **14 Complete Views**: Home, About Company, Robot Catalog, Humanoid Robots, Industrial Robots, AI Robotics, Robot Details (with interactive 360° viewer), Robot Cost Calculator, Custom Robot Design, Request a Quote, My Orders, Contact Us, Admin Login, and **MY DESK** Private Admin Dashboard.
- **Live Cost Calculator**: Automatic base price, accessories, AI software package, sensors, camera systems, custom features, installation, training, warranty, delivery location shipping, quantity discounts, and taxes.
- **MY DESK Admin Dashboard**: Full CRUD for robots & categories, permanent cloud image/video upload (Supabase Storage), live calculator pricing editor, order status pipeline (9 statuses), customer directory, Excel/CSV report export, and website content editor.
- **Automatic Email Notifications**: Every order, quote request, custom robot inquiry, and contact submission triggers `/api/notify` (Resend API) to **langaliyadevin@gmail.com** without exposing API keys in frontend code.

---

## Setup & Deployment Guide

### 1. Supabase Setup (Database, Auth & Permanent Image Storage)
1. Create a free project at [supabase.com](https://supabase.com).
2. Open **SQL Editor** in your Supabase Dashboard, paste the contents of `supabase/schema.sql`, and click **Run**.
3. This creates:
   - Tables: `categories`, `robots`, `customers`, `orders`, `calculator_pricing`, `site_content`
   - Public storage bucket: `robot-media` (for permanent robot images and videos)
   - Row-Level Security (RLS) policies
4. In **Authentication → Users**, create your admin user (e.g., `langaliyadevin@gmail.com`), then run:
   ```sql
   insert into public.customers (id, full_name, email, role)
   values ('<USER_UUID_FROM_AUTH>', 'Devin Langaliya', 'langaliyadevin@gmail.com', 'admin')
   on conflict (id) do update set role = 'admin';
   ```
5. Copy your **Project URL** and **anon public key** from **Project Settings → API**.

### 2. Resend Email Setup (Serverless Notification API)
1. Create an account at [resend.com](https://resend.com) and generate an API key.
2. Verify your sending domain (or use `onboarding@resend.dev` during testing).
3. All email notifications are routed through `api/notify.js` on Vercel so `RESEND_API_KEY` stays strictly server-side.

### 3. Deploy to Vercel
1. Push this folder (`apex-robotics-platform/`) to GitHub, GitLab, or Bitbucket — or run `npx vercel --prod` from the folder.
2. In **Vercel Project Settings → Environment Variables**, add:
   - `RESEND_API_KEY` = `re_...`
   - `ADMIN_NOTIFY_EMAIL` = `langaliyadevin@gmail.com`
   - `RESEND_FROM_EMAIL` = `Apex Robotics <notifications@yourdomain.com>`
3. Deploy! Once live, open **Admin Login → MY DESK → Cloud & API Settings**, paste your **Supabase URL** and **Supabase Anon Key**, and click **Save & Test Connection**.
4. In standalone/demo mode (before connecting Supabase), the app automatically uses local browser persistence so all features, calculator, cart, orders, and MY DESK work out-of-the-box.

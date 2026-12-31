# ResumeHub
১. Node.js 18.17 বা নতুন ভার্সন ইনস্টল করুন।
২. supabase.com এ ফ্রি প্রজেক্ট খুলুন।
৩. SQL Editor এ `supabase/migrations/001_init.sql` এর পুরো কোড Run করুন।
৪. প্রজেক্টের URL ও anon key `.env.local` ফাইলে বসান।
৫. `npm install` তারপর `npm run dev` চালান, http://localhost:3000 খুলুন।

## প্রথম অ্যাডমিন
রেজিস্টার করার পর SQL Editor এ চালান:

    update profiles set role='admin' where email='আপনার@ইমেইল';

## অনলাইনে দেওয়া
GitHub এ আপলোড করে Vercel এ import করুন, একই দুটি environment variable দিন।
Supabase > Authentication > URL Configuration এ আপনার সাইটের ঠিকানা দিন।

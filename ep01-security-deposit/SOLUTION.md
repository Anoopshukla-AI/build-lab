# Episode 01 — Security Deposit Itch (94.5)

## Problem (Razorpay Fix My Itch)

> Why can't tenants get their security deposits back without disputes?
> Itch Score: **94.5** · Category: Real Estate
> Source: https://razorpay.com/m/fix-my-itch/

Rule of this channel: sirf Itch Score **85+** wali problems.

## Problem ko samjho

Tenant 2-3 mahine ka rent deposit deta hai — aksar ₹50,000 se ₹2,00,000 tak. Ghar chhodte waqt:

- Owner kehta hai "paint kharab, sofa toota, safai ka kharcha" — bina proof ke katoti
- Move-in ke time ki photos/condition ka koi record nahi hota
- Agreement mein deposit return ki date aur deductions clear nahi hote
- Tenant ke paas ladne ka time nahi, paisa atak jaata hai ya aadha milta hai

Dard dono taraf hai: imaandaar owner ko bhi asli damage ka proof chahiye, tenant ko apna paisa.

Asli jad: **proof ka koi system nahi hai.** Move-in aur move-out ke beech ka record hi gayab hai.

## Solution — Deposit Proof System (AI automation)

Ek workflow jo deposit ko dispute-proof banata hai:

1. **Move-in record**: tenant WhatsApp par har room ki photo/video bhejta hai, AI condition note banata hai (deewaar, floor, fittings), timestamp ke saath save. Owner ko wahi report approve karne jaati hai.
2. **Agreement pack**: deposit amount, return date, allowed deductions — ek saaf document, dono ke sign ke saath.
3. **Move-out compare**: jaate waqt phir photos, AI purani condition se compare karke farq ki list banata hai — kya naya damage hai, kya pehle se tha.
4. **Settlement sheet**: deposit − sirf proven deductions = return amount, date ke saath. Reminder automatic jab tak paisa wapas na mile.

Owner sirf approve karta hai. Jhagda proof se khatm, awaaz se nahi.

## Kya chahiye

- n8n instance (cloud ya self-hosted)
- WhatsApp Business number (photos lene ke liye)
- AI provider API key (photo condition notes + compare)
- Google Drive/Sheets (record rakhne ke liye)

## Paisa kahan bachta hai

- Tenant: bina wajah ki katoti band, deposit time par wapas
- Owner/PG operator: asli damage ka proof, khaali ghar jaldi dobara rent par
- PG/hostel/co-living operators ke liye ye roz ka kaam hai — wahi pehle customer hain

## Sale ka raasta

- Kit: ready-to-import n8n workflow + setup guide (Gumroad)
- Setup service: PG/co-living operator ke liye done-for-you lagana

## Video plan (The Build Lab)

- Hook (0-3s): "94.5 score. Razorpay ki list ki sabse badi problem — security deposit."
- Problem numbers ke saath: kitna paisa, kitne tenant, katoti kaise hoti hai
- Live demo: move-in photo → AI condition report → move-out compare → settlement sheet
- End: solution document GitHub par, kit/setup ka raasta description mein

## Status

- [x] Problem chuna (94.5), solution document ready
- [ ] Script approval
- [ ] Workflow JSON ready-to-import
- [ ] Video + thumbnail
- [ ] Upload (user approval ke baad)

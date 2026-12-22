# Episode 01 — Invoice Itch

## Problem (Razorpay Fix My Itch)

> Why do micro-SMEs waste 10+ hours weekly on invoice management?
> Itch Score: 67.5 · Category: B2B Services
> Source: https://razorpay.com/m/fix-my-itch/

## Problem ko samjho

Chhota business (kirana wholesaler, distributor, service shop) har hafte:

- WhatsApp par order leta hai, phir haath se bill banata hai
- GST details alag se check karta hai, galti par invoice dobara
- Tally/accounting mein wahi entry phir se type karta hai
- Payment follow-up bhool jaata hai, paisa atka rehta hai

10+ ghante hafte ke = mahine ke 40+ ghante. Ek part-time employee ke barabar time, sirf copy-paste mein.

## Solution — AI Invoice Pipeline (n8n)

Ek workflow, chaar kaam:

1. **WhatsApp order → invoice**: customer ka message aate hi AI items, quantity, rate nikaalta hai, GST ke saath invoice draft banata hai
2. **GST check**: GSTIN format + tax slab auto-verify, galti ho to owner ko alert
3. **Tally sync**: approved invoice seedha accounting mein entry, dobara typing nahi
4. **Payment follow-up**: due date par polite WhatsApp reminder, paid hote hi band

Owner sirf approve karta hai. Baaki sab automatic.

## Kya chahiye

- n8n instance (cloud ya self-hosted)
- WhatsApp Business number
- AI provider API key (extraction ke liye)
- Tally / accounting export

## Paisa kahan bachta hai

- 40 ghante/mahina manual kaam khatm
- GST galtiyon par rework khatm
- Follow-up automatic = payment jaldi

## Video plan (The Build Lab)

- Hook (0-3s): "Hafte ke 10 ghante sirf bill banane mein? Razorpay ki list mein ye problem 67.5 score par hai."
- Problem samjhao numbers ke saath
- Live build demo: WhatsApp message → 8 second mein invoice
- End: solution kharidne ka raasta (kit/setup)

## Status

- [x] Problem chuna, solution document ready
- [ ] Script approval
- [ ] Workflow JSON ready-to-import
- [ ] Video + thumbnail
- [ ] Upload (user approval ke baad)

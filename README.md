# PSX Stocks Dashboard — Vercel Deploy Attempt

## ⚠️ Zaroori Warning
Vercel ka Python runtime (`@vercel/python`) **serverless functions** ke liye
bana hai — request aata hai, function chalta hai, response jata hai, function
band ho jata hai. Streamlit ek **persistent server** hai jo WebSocket ke
zariye continuously browser se connected rehta hai (sidebar clicks, buttons,
live updates sab isi connection se hote hain).

Yeh mismatch fundamental hai:
- Build shayad successfully ho jaye
- Lekin app open karne par white screen, "connection lost", ya buttons
  kaam na karna jaisi problems bohot common hain
- Free tier par 10-second execution timeout bhi issue create karega
  (PSX data download mein zyada time lagta hai)

Agar yeh kaam na kare, **Streamlit Community Cloud** (free, official support)
sabse reliable option hai.

## Deploy Steps (Vercel try karne ke liye)

1. Vercel CLI install karein (agar nahi hai):
   ```
   npm install -g vercel
   ```

2. Is folder ke andar se login aur deploy karein:
   ```
   vercel login
   vercel --prod
   ```

3. Ya GitHub route:
   - Is poore folder (`app.py`, `requirements.txt`, `vercel.json`) ko
     ek naye GitHub repo mein push karein
   - vercel.com par jaake "Add New Project" → GitHub repo import karein
   - Vercel khud `vercel.json` detect kar lega, "Deploy" dabayein

## Files
- `app.py` — aapka Streamlit dashboard (original file se copy)
- `requirements.txt` — Python dependencies
- `vercel.json` — build & routing config, Streamlit headless mode env vars set karta hai

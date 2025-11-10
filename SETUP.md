# Radisson Blu Payment Gateway - Setup Guide

This guide will walk you through setting up the Radisson Blu Payment Gateway from scratch. Follow each step carefully.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Initial Setup](#initial-setup)
3. [Generate RSA Keys](#generate-rsa-keys)
4. [Configure Environment Variables](#configure-environment-variables)
5. [Register with Vult](#register-with-vult)
6. [Local Development](#local-development)
7. [Testing Payments](#testing-payments)
8. [Deploy to Production](#deploy-to-production)
9. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before you begin, ensure you have:

- **Node.js** 18.x or higher installed
- **npm** or **yarn** package manager
- **OpenSSL** for generating RSA keys (usually pre-installed on macOS/Linux)
- **Git** for version control
- **Vercel Account** (for deployment)
- **ngrok Account** (optional, for local webhook testing)

---

## Initial Setup

### 1. Clone or Download the Project

\`\`\`bash
# If using Git
git clone <repository-url>
cd radisson-blu-payment

# Or download and extract the ZIP file
\`\`\`

### 2. Install Dependencies

\`\`\`bash
npm install
\`\`\`

This will install all required packages including Next.js, React, Tailwind CSS, and UI components.

---

## Generate RSA Keys

The Vult API requires RSA-4096 encryption for secure communication. You need to generate a key pair.

### Step 1: Generate Private Key

\`\`\`bash
openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:4096
\`\`\`

This creates a file called \`private_key.pem\` in your current directory.

### Step 2: Extract Public Key

\`\`\`bash
openssl rsa -pubout -in private_key.pem -out public_key.pem
\`\`\`

This creates \`public_key.pem\` - you'll send this to Vult Staff.

### Step 3: Convert Public Key to Base64

\`\`\`bash
# On macOS/Linux
cat public_key.pem | base64

# On Windows (PowerShell)
[Convert]::ToBase64String([System.IO.File]::ReadAllBytes("public_key.pem"))
\`\`\`

**Important**: Save this Base64 string - you'll need it when registering with Vult.

### Step 4: Secure Your Private Key

\`\`\`bash
# Move keys to a secure location
mkdir -p keys
mv private_key.pem keys/
mv public_key.pem keys/

# Set proper permissions (Unix systems)
chmod 600 keys/private_key.pem
\`\`\`

**Never commit your private key to version control!**

---

## Configure Environment Variables

### Step 1: Create Local Environment File

\`\`\`bash
cp .env.example .env.local
\`\`\`

### Step 2: Edit .env.local

Open \`.env.local\` in your text editor and fill in the values:

\`\`\`env
# Vult API Configuration
VULT_API_URL=https://stage.vultme.io/api
VULT_MERCHANT_ID=f035fe2f-3488-437c-9249-1e770694e8d9

# RSA Private Key
VULT_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----
MIIJQwIBADANBgkqhkiG9w0BAQEFAASCCS0wggkpAgEAAoICAQC7...
(paste your entire private key here, including BEGIN/END lines)
...END PRIVATE KEY-----"

# Webhook Authentication
WEBHOOK_USERNAME=vultwebhook
WEBHOOK_PASSWORD=supersecret123
\`\`\`

#### How to Get Private Key Value:

**Option 1: Copy entire file contents**
\`\`\`bash
cat keys/private_key.pem
\`\`\`

Copy the output (including BEGIN/END lines) and paste between the quotes.

**Option 2: Use a code editor**
Open \`keys/private_key.pem\` in your editor, copy all contents, paste in .env.local

**Important**: 
- Keep the private key as a multi-line string in quotes
- Include the BEGIN PRIVATE KEY and END PRIVATE KEY lines
- Don't remove line breaks

---

## Register with Vult

Contact Vult Staff (support@vultme.io or your account manager) with the following information:

### Required Information:

1. **Merchant Name**: Radisson Blu
2. **Business Type**: Hotel/Hospitality
3. **Webhook URL**: 
   - Development: `https://your-ngrok-url.ngrok-free.app/api/webhook`
   - Production: `https://your-domain.com/api/webhook`
4. **Webhook Authentication**:
   - Username: `vultwebhook`
   - Password: `supersecret123`
5. **Public Key**: (Base64 string from earlier step)
6. **Payment Methods**: Request support for:
   - Vult In-App payments
   - Card payments (Mastercard/Visa)
7. **Currency Support**: Request:
   - SLE (Sierra Leonean Leone)
   - USD (US Dollar)

### What You'll Receive:

After approval, Vult will provide:
- **Merchant ID** (update in .env.local)
- **API Access** to staging environment
- **Confirmation** of webhook setup
- **Test credentials** (if needed)

---

## Local Development

### Step 1: Start Development Server

\`\`\`bash
npm run dev
\`\`\`

Visit: `http://localhost:3000`

You should see the Radisson Blu payment page.

### Step 2: Set Up ngrok (for webhook testing)

Webhooks need a public URL. Use ngrok to expose your local server:

\`\`\`bash
# Install ngrok
npm install -g ngrok

# Start ngrok tunnel
ngrok http 3000
\`\`\`

You'll see output like:
\`\`\`
Forwarding: https://abc123.ngrok-free.app -> http://localhost:3000
\`\`\`

### Step 3: Update Environment with ngrok URL

Add to your \`.env.local\`:

\`\`\`env
WEBHOOK_URL=https://abc123.ngrok-free.app/api/webhook
PUBLIC_NGROK_ORIGIN=https://abc123.ngrok-free.app
\`\`\`

**Important**: 
- Restart your dev server after updating .env.local
- ngrok URLs change each time you restart (unless you have a paid account)
- Update Vult Staff with your ngrok URL for testing

---

## Testing Payments

### Test Flow 1: In-App Payment (Vult)

1. Open the payment page
2. Enter amount: `10.00`
3. Select currency: **SLE** or **USD**
4. Click **In-App (Vult)**
5. Click **Proceed to Payment**
6. On mobile: Vult app should open
7. On desktop: Link will be displayed

**Expected Console Logs:**
\`\`\`
[Vult Payment] Request received
[Vult Payment] Order ID: AB1234
[Vult Payment] Amount: 10.00
[Vult Payment] Currency: SLE
[Vult Payment] Generating signature...
[Vult Payment] Signature generated, calling Vult API...
[Vult Payment] Vult API response status: 200
[Vult Payment] Payment link generated successfully
\`\`\`

### Test Flow 2: Card Payment

1. Enter amount: `25.00`
2. Select currency: **USD**
3. Click **Credit/Debit Card**
4. Click **Proceed to Payment**
5. Mastercard checkout should open in new tab

**Expected Console Logs:**
\`\`\`
[Card Payment] Request received
[Card Payment] Order ID: CD5678
[Card Payment] Amount: 25.00
[Card Payment] Currency: USD
[Card Payment] Generating signature...
[Card Payment] Signature generated, calling Vult API...
[Card Payment] Vult API response status: 200
[Card Payment] Payment link generated successfully
\`\`\`

### Test Flow 3: Mobile Money (MOMO)

1. Enter amount: `50.00`
2. Currency should be **SLE** (enforced)
3. Click **Mobile Money**
4. Click **Proceed to Payment**
5. Code should appear (e.g., `MOMO-EF9012-ABCD`)
6. Click code to copy

**Expected Console Logs:**
\`\`\`
[MOMO Payment] Request received
[MOMO Payment] Order ID: EF9012
[MOMO Payment] Amount: 50.00
[MOMO Payment] Currency: SLE
[MOMO Payment] Generated MOMO code: MOMO-EF9012-ABCD
[MOMO Payment] Code generation successful
\`\`\`

### Test Flow 4: MOMO Currency Validation

1. Enter amount: `100.00`
2. Select currency: **USD**
3. Click **Mobile Money**
4. Currency should automatically switch to **SLE**
5. Toast notification: "Currency Changed - Mobile Money only accepts SLE"

### Test Webhook

After completing a payment in Vult's system, your webhook should receive a callback:

**Expected Console Logs:**
\`\`\`
[Webhook] Received payment notification
[Webhook] Order ID: AB1234
[Webhook] Vult Request ID: 123456789
[Webhook] Status: completed
[Webhook] Payment marked as completed
\`\`\`

---

## Deploy to Production

### Step 1: Push to GitHub

\`\`\`bash
git add .
git commit -m "Initial Radisson Blu payment gateway"
git push origin main
\`\`\`

### Step 2: Deploy to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Click **Add New Project**
3. Import your GitHub repository
4. Vercel will auto-detect Next.js

### Step 3: Configure Environment Variables

In Vercel Dashboard:
1. Go to **Project Settings** → **Environment Variables**
2. Add each variable from your .env.local:
   - `VULT_API_URL`
   - `VULT_MERCHANT_ID`
   - `VULT_PRIVATE_KEY`
   - `WEBHOOK_USERNAME`
   - `WEBHOOK_PASSWORD`

**Important**: 
- Use the same values from .env.local
- Do NOT add WEBHOOK_URL or PUBLIC_NGROK_ORIGIN in production
- Set environment to "Production"

### Step 4: Deploy

Click **Deploy** - Vercel will build and deploy your app.

### Step 5: Update Vult Webhook URL

After deployment, you'll get a URL like: `https://radisson-blu-payment.vercel.app`

Contact Vult Staff to update webhook URL to:
\`\`\`
https://radisson-blu-payment.vercel.app/api/webhook
\`\`\`

### Step 6: Test Production

1. Visit your production URL
2. Complete a test payment
3. Verify webhook receives callback
4. Check Vercel logs for any errors

---

## Troubleshooting

### Issue: "Payment service not configured"

**Cause**: Missing environment variables

**Solution**:
1. Check .env.local has all required variables
2. Restart dev server: `npm run dev`
3. For Vercel: Check environment variables in dashboard

### Issue: "Failed to generate payment link"

**Cause**: Invalid signature or incorrect API credentials

**Solution**:
1. Verify VULT_MERCHANT_ID is correct
2. Check private key is properly formatted (includes BEGIN/END lines)
3. Confirm public key was sent to Vult Staff
4. Check console logs for specific error message

### Issue: Webhook not receiving callbacks

**Cause**: Incorrect webhook URL or authentication

**Solution**:
1. Verify webhook URL is publicly accessible
2. Test webhook endpoint: 
   \`\`\`bash
   curl -X POST https://your-domain.com/api/webhook \
     -u vultwebhook:supersecret123 \
     -H "Content-Type: application/json" \
     -d '{"orderId":"TEST123","vultRequestId":"456","status":"completed"}'
   \`\`\`
3. Check webhook credentials match what you gave Vult
4. Review Vercel logs for errors

### Issue: "Mobile Money only accepts SLE currency"

**Cause**: Attempting to use USD with MOMO

**Solution**: This is expected behavior. MOMO only supports SLE currency. The UI should auto-switch to SLE when MOMO is selected.

### Issue: Order ID not generating

**Cause**: API endpoint not responding

**Solution**:
1. Check browser console for errors
2. Test endpoint manually:
   \`\`\`bash
   curl -X POST http://localhost:3000/api/generate-order-id
   \`\`\`
3. Restart dev server

### Issue: Copy to clipboard not working

**Cause**: Browser security restrictions

**Solution**: 
- Ensure site is accessed via HTTPS (in production)
- Check browser console for permission errors
- Some browsers block clipboard API on HTTP

### Issue: Payment link not opening on mobile

**Cause**: User agent detection or app not installed

**Solution**:
1. Ensure Vult app is installed on mobile device
2. Try opening link manually
3. Check console logs for generated link

---

## Getting Help

### Documentation
- Main README: `README.md`
- API Documentation: See code comments in `app/api/` directory
- Type Definitions: `lib/payment-types.ts`

### Console Logs
All API routes have comprehensive logging. Check:
- **Browser Console**: Frontend errors and API responses
- **Terminal**: Backend API logs (local dev)
- **Vercel Logs**: Production logs in Vercel dashboard

### Support Contacts
- **Vult API Support**: support@vultme.io
- **Technical Issues**: Check GitHub issues or contact dev team
- **Deployment Issues**: Vercel support

---

## Security Checklist

Before going live, ensure:

- [ ] Private key is secure and not in version control
- [ ] .env.local is in .gitignore
- [ ] Webhook uses strong username/password
- [ ] All environment variables set in Vercel
- [ ] HTTPS is enabled (Vercel does this automatically)
- [ ] Test all payment flows in staging
- [ ] Webhook authentication is working
- [ ] Error messages don't expose sensitive data
- [ ] Console logs don't include private keys or tokens

---

## Next Steps

After setup is complete:

1. **Test thoroughly** in staging environment
2. **Document** any custom modifications
3. **Train team** on how to monitor payments
4. **Set up monitoring** for webhook failures
5. **Plan** for production launch

---

© 2025 Radisson Blu. All rights reserved.
\`\`\`

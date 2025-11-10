# Radisson Blu Payment Gateway

A modern, secure payment processing system for Radisson Blu hotel reservations. This single-page application supports multiple payment methods including Vult in-app payments, credit/debit cards, and mobile money (MOMO) with multi-currency support.

## 🚀 Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **UI Components**: shadcn/ui
- **Payment Integration**: Vult Payment Gateway API
- **Deployment**: Vercel

## 📁 Project Structure

\`\`\`
radisson-blu-payment/
├── app/
│   ├── api/                      # Backend API routes
│   │   ├── generate-order-id/    # Order ID generation endpoint
│   │   │   └── route.ts
│   │   ├── payment/              # Payment processing endpoints
│   │   │   ├── vult/             # Vult in-app payment
│   │   │   │   └── route.ts
│   │   │   ├── card/             # Card payment (Mastercard)
│   │   │   │   └── route.ts
│   │   │   └── momo/             # Mobile money payment
│   │   │       └── route.ts
│   │   └── webhook/              # Vult webhook handler
│   │       └── route.ts
│   ├── layout.tsx                # Root layout with metadata
│   ├── page.tsx                  # Main payment page
│   └── globals.css               # Global styles and theme
├── components/
│   ├── payment-form.tsx          # Main payment form component
│   └── ui/                       # shadcn/ui components
├── lib/
│   ├── payment-types.ts          # TypeScript interfaces
│   ├── crypto-signature.ts       # RSA signature generation
│   └── order-id-generator.ts     # Order ID generation utility
└── README.md                     # This file
\`\`\`

## 📄 File Responsibilities

### Backend (API Routes)

#### `/app/api/generate-order-id/route.ts`
- **Purpose**: Generates unique 6-character order IDs
- **Format**: 2 uppercase letters + 4 digits (e.g., AB1234)
- **Method**: POST
- **Response**: `{ success: boolean, orderId: string }`

#### `/app/api/payment/vult/route.ts`
- **Purpose**: Generates Vult in-app payment links
- **Method**: POST
- **Input**: `{ orderId: string, amount: string, currency: "SLE" | "USD" }`
- **Process**: 
  1. Validates input and currency
  2. Generates RSA-4096 signature
  3. Calls Vult API with 'vult' type and selected currency
  4. Returns payment link
- **Mobile Behavior**: Opens Vult app on mobile devices
- **Supported Currencies**: SLE (Sierra Leonean Leone), USD (US Dollar)

#### `/app/api/payment/card/route.ts`
- **Purpose**: Generates Mastercard checkout links
- **Method**: POST
- **Input**: `{ orderId: string, amount: string, currency: "SLE" | "USD" }`
- **Process**: Same as Vult but with 'card' type
- **Behavior**: Opens Mastercard checkout in new tab
- **Supported Currencies**: SLE (Sierra Leonean Leone), USD (US Dollar)

#### `/app/api/payment/momo/route.ts`
- **Purpose**: Generates mobile money payment codes
- **Method**: POST
- **Input**: `{ orderId: string, amount: string, currency: "SLE" }`
- **Process**: Generates formatted code: `MOMO-{OrderID}-{Checksum}`
- **Feature**: Tap-to-copy functionality
- **Currency Restriction**: ONLY accepts SLE (enforced on backend)
- **Validation**: Returns 400 error if USD is sent

#### `/app/api/webhook/route.ts`
- **Purpose**: Receives payment status updates from Vult
- **Method**: POST
- **Authentication**: Basic Auth (username/password)
- **Payload**: `{ orderId, vultRequestId, status }`
- **Statuses**: 
  - `completed`: Payment successful
  - `failed`: Payment failed (order stays pending for retry)

### Frontend Components

#### `/components/payment-form.tsx`
- **Purpose**: Main interactive payment form
- **Features**:
  - Auto-generated order ID display
  - Amount input with validation
  - Currency selector (SLE/USD)
  - Payment method selection (3 options)
  - Visual feedback with icons and animations
  - Loading states
  - Success/error notifications
  - Copy-to-clipboard for MOMO codes
  - Responsive design
- **Currency Logic**:
  - Defaults to SLE
  - USD button disabled when MOMO selected
  - Auto-switches to SLE when MOMO selected with USD
  - Shows warning message for MOMO SLE-only restriction
  - Payment button shows amount with selected currency

#### `/app/page.tsx`
- **Purpose**: Main landing page
- **Features**:
  - Radisson Blu branding
  - Gradient background with decorative elements
  - Centered payment form
  - Security badge
  - Responsive layout

### Utilities

#### `/lib/crypto-signature.ts`
- **Purpose**: RSA-4096 signature generation for Vult API
- **Algorithm**: RSA-SHA512 with PSS padding
- **Output**: Base64 encoded signature
- **Header**: `X-Vult-Merchant-Signature`

#### `/lib/order-id-generator.ts`
- **Purpose**: Generate and validate order IDs
- **Functions**:
  - `generateOrderId()`: Creates 6-character ID
  - `isValidOrderId()`: Validates format

#### `/lib/payment-types.ts`
- **Purpose**: TypeScript type definitions
- **Types**: PaymentType, Currency, PaymentRequest, PaymentResponse, etc.

### Styling

#### `/app/globals.css`
- **Theme**: Navy blue primary (Radisson Blu brand)
- **Colors**: 
  - Primary: Navy blue (#1C2E5C approximation)
  - Background: Off-white with subtle blue tint
  - Accents: Lighter blues and grays
- **Features**: Dark mode support, smooth animations

## 🔧 Setup Instructions

### 1. Environment Variables

Create a `.env.local` file in the root directory:

\`\`\`env
# Vult API Configuration
VULT_API_URL=https://stage.vultme.io/api
VULT_MERCHANT_ID=f035fe2f-3488-437c-9249-1e770694e8d9

# RSA Private Key (format: paste full key with line breaks)
VULT_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----
Your private key here
-----END PRIVATE KEY-----"

# Webhook Authentication
WEBHOOK_USERNAME=vultwebhook
WEBHOOK_PASSWORD=supersecret123

# Optional: Webhook URL for local testing (ngrok)
WEBHOOK_URL=https://your-ngrok-url.ngrok-free.app/api/webhook
PUBLIC_NGROK_ORIGIN=https://your-ngrok-url.ngrok-free.app
\`\`\`

**Important Notes**:
- The private key should be pasted as a multi-line string in quotes
- For production, remove WEBHOOK_URL and PUBLIC_NGROK_ORIGIN
- Never commit `.env.local` to version control

### 2. Generate RSA Keys

\`\`\`bash
# Generate private key
openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:4096

# Extract public key
openssl rsa -pubout -in private_key.pem -out public_key.pem

# Convert public key to Base64 (for Vult Staff)
cat public_key.pem | base64
\`\`\`

### 3. Register with Vult

Contact Vult Staff and provide:
1. Merchant name: "Radisson Blu"
2. Webhook URL: `https://your-domain.com/api/webhook`
3. Webhook credentials (username/password)
4. Base64-encoded public key
5. Request card payment support
6. Request multi-currency support (SLE and USD)

### 4. Install Dependencies

\`\`\`bash
npm install
\`\`\`

### 5. Run Development Server

\`\`\`bash
npm run dev
\`\`\`

Visit `http://localhost:3000`

## 💱 Currency Support

### Overview
The payment system supports two currencies:
- **SLE (Sierra Leonean Leone)** - Default currency
- **USD (US Dollar)** - Available for Vult and Card payments

### Currency Rules

| Payment Method | SLE Support | USD Support | Notes |
|---------------|-------------|-------------|-------|
| In-App (Vult) | ✅ Yes | ✅ Yes | Both currencies supported |
| Card Payment | ✅ Yes | ✅ Yes | Both currencies supported |
| Mobile Money | ✅ Yes | ❌ No | **SLE ONLY** - enforced on backend |

### User Experience
1. **Default**: Currency defaults to SLE on page load
2. **MOMO Selection**: 
   - If user selects MOMO with USD active, currency automatically switches to SLE
   - Toast notification informs user of the change
   - USD button becomes disabled
   - Warning message displays: "Mobile Money payments only accept SLE currency"
3. **Currency Display**: 
   - Amount label shows current currency: "Amount (SLE)" or "Amount (USD)"
   - Payment button shows full amount with currency: "Pay 100.00 SLE"

### Backend Implementation
- All payment endpoints accept `currency` parameter
- MOMO endpoint validates and rejects non-SLE currencies with 400 error
- Currency is passed to Vult API in the payload
- Console logs include currency for debugging

## 🎨 Design Features

### Visual Elements
- **Brand Colors**: Navy blue primary matching Radisson Blu logo
- **Typography**: Geist font family (sans-serif for UI, mono for codes)
- **Icons**: Lucide React icons for payment methods
- **Animations**: Smooth fade-in, slide-in, scale transitions
- **Backgrounds**: Subtle gradient with decorative blur elements

### Interactive Features
- **Hover Effects**: Cards scale and highlight on hover
- **Click Effects**: Visual feedback on payment selection
- **Loading States**: Spinner animation during processing
- **Toasts**: Success/error notifications
- **Copy Feedback**: Instant clipboard copy confirmation
- **Currency Toggle**: Button-style toggle between SLE and USD
- **Disabled States**: USD button disabled for MOMO payments

### Responsive Design
- **Mobile**: Single column, larger touch targets
- **Tablet**: Optimized spacing
- **Desktop**: Centered content with max-width
- **Breakpoints**: Tailwind's standard breakpoints (sm, md, lg, xl)

## 🔐 Security

### Payment Security
- RSA-4096 encryption for API signatures
- HTTPS required for all communications
- Environment variables for sensitive data
- Basic Auth for webhook endpoint
- Input validation on both client and server
- Currency validation on backend

### Best Practices
- Sanitized error messages
- Secure random order ID generation
- No sensitive data in client-side code
- Server-side currency enforcement for MOMO

## 📡 Payment Flow

### In-App Payment (Vult)
1. User enters amount
2. Selects currency (SLE or USD)
3. Selects "In-App (Vult)"
4. Clicks "Proceed to Payment"
5. Backend generates payment link via Vult API with selected currency
6. If mobile: Opens Vult app directly
7. If desktop: Displays link to use on mobile

### Card Payment
1. User enters amount
2. Selects currency (SLE or USD)
3. Selects "Credit/Debit Card"
4. Clicks "Proceed to Payment"
5. Backend generates Mastercard checkout link with selected currency
6. Opens checkout page in new tab
7. User completes payment on Mastercard gateway

### Mobile Money (MOMO)
1. User enters amount
2. Currency must be SLE (enforced)
3. Selects "Mobile Money"
4. Clicks "Proceed to Payment"
5. Backend generates MOMO code (validates SLE currency)
6. Displays code with tap-to-copy feature
7. User copies code and completes payment via MOMO service

## 🔔 Webhook Handling

The webhook endpoint (`/api/webhook`) receives payment status updates:

### Payload Structure
\`\`\`json
{
  "orderId": "AB1234",
  "vultRequestId": "123456",
  "status": "completed"
}
\`\`\`

### Status Handling
- **completed**: Order marked as successful
- **failed**: Order stays pending (user can retry)

### Authentication
- Basic Auth required
- Credentials set in environment variables
- 401 response for invalid credentials

## 🐛 Debugging

### Backend Console Logs
All API routes include comprehensive logging:
- Request received
- Input validation (including currency)
- API calls
- Response status
- Error details

### Log Format
\`\`\`
[Route Name] Action description
\`\`\`

### Example Logs
\`\`\`
[Vult Payment] Request received
[Vult Payment] Order ID: AB1234
[Vult Payment] Amount: 100.00
[Vult Payment] Currency: USD
[Vult Payment] Generating signature...
[Vult Payment] Signature generated, calling Vult API...
[Vult Payment] Vult API response status: 200
[Vult Payment] Payment link generated successfully
\`\`\`

\`\`\`
[MOMO Payment] Request received
[MOMO Payment] Order ID: CD5678
[MOMO Payment] Amount: 50.00
[MOMO Payment] Currency: USD
[MOMO Payment] Invalid currency - MOMO only accepts SLE
\`\`\`

## 📱 Mobile Device Detection

The system detects mobile devices to provide optimal UX:

\`\`\`javascript
const isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);
\`\`\`

- **Mobile + Vult**: Opens app directly
- **Desktop + Vult**: Shows link for mobile use
- **Card payments**: Always open in new tab

## 🚀 Deployment

### Vercel (Recommended)
1. Push code to GitHub
2. Import project in Vercel
3. Add environment variables in Vercel dashboard
4. Deploy

### Environment Variables in Vercel
Go to Project Settings → Environment Variables and add:
- `VULT_API_URL`
- `VULT_MERCHANT_ID`
- `VULT_PRIVATE_KEY`
- `WEBHOOK_USERNAME`
- `WEBHOOK_PASSWORD`

**Note**: Do NOT add `WEBHOOK_URL` or `PUBLIC_NGROK_ORIGIN` in production

## 📚 API Documentation Reference

This project implements the Vult Payment Gateway API as documented in the provided `crypto.ts` file. Key endpoints used:

- **Payment Link Generation**: `POST /merchants/private/v1/payment-links`
- **Signature Header**: `X-Vult-Merchant-Signature`
- **Signature Algorithm**: RSA-4096 + SHA512 + PSS padding + Base64
- **Currency Support**: SLE and USD (depending on payment method)

## 🤝 Team Collaboration

### For Developers
- Read code comments for implementation details
- Check console logs for debugging
- Follow TypeScript types for data structures
- Use the utilities in `/lib` for common operations
- Currency validation is enforced on backend
- MOMO only accepts SLE - this is validated server-side

### For Designers
- Theme colors defined in `globals.css`
- Component styles use Tailwind classes
- Icons from Lucide React library
- Brand assets in public folder
- Currency toggle uses button group pattern

### For Product Managers
- Payment flow documented above
- User journey is single-page
- All payment methods supported
- Mobile-optimized experience
- Multi-currency support (except MOMO)
- Clear user feedback for currency restrictions

## 📞 Support

For technical issues:
1. Check console logs (browser and server)
2. Verify environment variables
3. Confirm Vult merchant setup
4. Review API documentation
5. Ensure correct currency for payment method

## 📝 License

© 2025 Radisson Blu. All rights reserved.
\`\`\`

\`\`\`env file="" isHidden

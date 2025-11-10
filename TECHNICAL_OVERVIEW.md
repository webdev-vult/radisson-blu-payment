# Technical Overview - Radisson Blu Payment Gateway

This document provides a detailed technical explanation of how the payment gateway works, intended for developers who need to understand, maintain, or extend the system.

## Architecture

### High-Level Architecture

\`\`\`
┌─────────────┐
│   Browser   │
│  (User UI)  │
└──────┬──────┘
       │ HTTPS
       │
┌──────▼──────────────────────────────────────┐
│         Next.js App (Vercel)                │
│  ┌────────────────────────────────────┐    │
│  │  Frontend (React Components)       │    │
│  │  - payment-form.tsx                │    │
│  │  - Currency selection              │    │
│  │  - Payment method selection        │    │
│  └────────────┬───────────────────────┘    │
│               │ Fetch API                   │
│  ┌────────────▼───────────────────────┐    │
│  │  Backend (API Routes)              │    │
│  │  - /api/generate-order-id          │    │
│  │  - /api/payment/vult               │    │
│  │  - /api/payment/card               │    │
│  │  - /api/payment/momo               │    │
│  │  - /api/webhook                    │    │
│  └────────────┬───────────────────────┘    │
└───────────────┼──────────────────────────────┘
                │ HTTPS + RSA Signature
                │
┌───────────────▼───────────────────────────┐
│      Vult Payment Gateway API             │
│  - Payment link generation                │
│  - Card checkout                          │
│  - Webhook callbacks                      │
└───────────────────────────────────────────┘
\`\`\`

### Technology Stack

- **Framework**: Next.js 16 (App Router)
- **Runtime**: Node.js 18+
- **Language**: TypeScript 5+
- **Styling**: Tailwind CSS v4
- **UI Library**: shadcn/ui (Radix UI primitives)
- **Icons**: Lucide React
- **Crypto**: Node.js crypto module (RSA-4096)
- **Deployment**: Vercel (serverless functions)

---

## Data Flow

### 1. Order ID Generation

\`\`\`
User loads page → Frontend calls /api/generate-order-id
                ↓
         Generates 6-char ID (e.g., AB1234)
                ↓
         Returns to frontend
                ↓
         Displayed in read-only input
\`\`\`

**Implementation**: \`lib/order-id-generator.ts\`

\`\`\`typescript
export function generateOrderId(): string {
  const letters = Array.from({ length: 2 }, () => 
    String.fromCharCode(65 + Math.floor(Math.random() * 26))
  ).join("")
  
  const numbers = Array.from({ length: 4 }, () => 
    Math.floor(Math.random() * 10)
  ).join("")
  
  return \`\${letters}\${numbers}\`
}
\`\`\`

### 2. Payment Initiation (Vult/Card)

\`\`\`
User enters amount + currency → Selects Vult/Card → Clicks Pay
                ↓
Frontend sends POST to /api/payment/{type}
  Body: { orderId, amount, currency }
                ↓
Backend constructs Vult API request:
  {
    merchantId: "...",
    type: "vult" | "card",
    payload: { orderId, amount, currency }
  }
                ↓
Backend generates RSA-4096 signature:
  1. Stringify request body (no whitespace)
  2. Sign with SHA-512 + PSS padding
  3. Base64 encode
                ↓
Backend calls Vult API:
  POST /merchants/private/v1/payment-links
  Headers: X-Vult-Merchant-Signature
                ↓
Vult API returns payment link
                ↓
Backend returns to frontend
                ↓
Frontend redirects user (mobile) or opens tab (desktop)
\`\`\`

**Key Files**:
- \`app/api/payment/vult/route.ts\`
- \`app/api/payment/card/route.ts\`
- \`lib/crypto-signature.ts\`

### 3. Payment Initiation (MOMO)

\`\`\`
User enters amount → Currency forced to SLE → Selects MOMO → Clicks Pay
                ↓
Frontend sends POST to /api/payment/momo
  Body: { orderId, amount, currency: "SLE" }
                ↓
Backend validates currency === "SLE"
                ↓
Backend generates MOMO code:
  Format: MOMO-{orderId}-{checksum}
  Checksum: 4 chars based on orderId + amount
                ↓
Backend returns code to frontend
                ↓
Frontend displays code with copy-to-clipboard
\`\`\`

**Key File**: \`app/api/payment/momo/route.ts\`

### 4. Webhook Processing

\`\`\`
User completes payment in Vult/Mastercard
                ↓
Vult API sends POST to /api/webhook
  Headers: Authorization (Basic Auth)
  Body: { orderId, vultRequestId, status }
                ↓
Backend validates Basic Auth credentials
                ↓
Backend processes status:
  - "completed": Log success
  - "failed": Log failure (order stays pending)
                ↓
Backend returns 200 OK
\`\`\`

**Key File**: \`app/api/webhook/route.ts\`

---

## Cryptography

### RSA Signature Generation

The Vult API requires RSA-4096 signatures for authentication:

\`\`\`typescript
import crypto from "crypto"

export function generateVultSignature(
  body: object, 
  privateKey: string
): string {
  // Step 1: Stringify without whitespace
  const payload = JSON.stringify(body)
  
  // Step 2: Create signature
  const signature = crypto.sign(
    "sha512",              // Hash algorithm
    Buffer.from(payload),  // Data to sign
    {
      key: privateKey,
      padding: crypto.constants.RSA_PKCS1_PSS_PADDING,
      saltLength: crypto.constants.RSA_PSS_SALTLEN_DIGEST
    }
  )
  
  // Step 3: Base64 encode
  return signature.toString("base64")
}
\`\`\`

### Why RSA-4096?

- **Security**: 4096-bit keys are extremely secure
- **Non-repudiation**: Only holder of private key can create valid signatures
- **Integrity**: Any tampering with payload invalidates signature
- **Vult Requirement**: Specified in their API documentation

### Signature Verification (Vult's Side)

Vult verifies signatures using your public key:

\`\`\`
1. Receive request with signature in header
2. Extract body and reconstruct payload
3. Verify signature using merchant's public key
4. If valid: Process request
5. If invalid: Return 401 Unauthorized
\`\`\`

---

## Currency Handling

### Frontend Logic

\`\`\`typescript
const [currency, setCurrency] = useState<Currency>("SLE")  // Default

// When MOMO selected
setSelectedPayment("momo")
if (currency === "USD") {
  setCurrency("SLE")  // Force SLE
  showToast("Currency Changed - MOMO only accepts SLE")
}

// USD button disabled when MOMO selected
<Button disabled={selectedPayment === "momo"}>USD</Button>
\`\`\`

### Backend Validation

\`\`\`typescript
// In /api/payment/momo/route.ts
const { currency } = body

if (currency !== "SLE") {
  return NextResponse.json(
    { success: false, error: "Mobile Money only accepts SLE currency" },
    { status: 400 }
  )
}
\`\`\`

### Why Currency Restriction?

Mobile Money (MOMO) providers in Sierra Leone only support local currency (SLE). International currencies require different payment rails.

---

## Type System

All data structures are strongly typed:

\`\`\`typescript
// Payment types
export type PaymentType = "vult" | "card" | "momo"
export type Currency = "SLE" | "USD"

// Request structure
export interface PaymentRequest {
  orderId: string      // 6-char ID
  amount: string       // Decimal string
  currency: Currency   // SLE or USD
}

// Response structure
export interface PaymentResponse {
  success: boolean
  orderId: string
  paymentType: PaymentType
  link?: string       // For vult/card
  code?: string       // For momo
  error?: string      // If failed
}

// Vult API structures
export interface VultPaymentLinkForm {
  merchantId: string
  type: "card" | "vult"
  payload: {
    orderId: string
    amount: string
    currency: string
  }
}
\`\`\`

---

## Error Handling

### Frontend Errors

\`\`\`typescript
try {
  const response = await fetch("/api/payment/vult", { ... })
  const data = await response.json()
  
  if (!data.success) {
    // API returned error
    toast({ title: "Payment Failed", description: data.error })
  }
} catch (error) {
  // Network or parsing error
  toast({ title: "Error", description: "Failed to process payment" })
}
\`\`\`

### Backend Errors

\`\`\`typescript
// Validation errors (400)
if (!orderId || !amount) {
  return NextResponse.json(
    { success: false, error: "Order ID and amount are required" },
    { status: 400 }
  )
}

// Configuration errors (500)
if (!VULT_MERCHANT_ID) {
  return NextResponse.json(
    { success: false, error: "Payment service not configured" },
    { status: 500 }
  )
}

// External API errors
if (!response.ok) {
  const errorData = await response.json()
  console.error("[Route] Vult API error:", errorData)
  return NextResponse.json(
    { success: false, error: "Failed to generate payment link" },
    { status: response.status }
  )
}
\`\`\`

### Error Logging

All errors are logged with context:

\`\`\`typescript
console.error("[Route Name] Error type:", errorDetails)
\`\`\`

Format: \`[Component/Route] Description\`

---

## Performance Considerations

### Order ID Generation

- Runs once on page load
- No external API calls
- ~1ms execution time

### Payment Processing

- Single API call to Vult
- Signature generation: ~10-20ms
- Network latency: 100-500ms (depends on Vult)
- Total: 200-600ms typically

### Optimizations

1. **No Database**: All state is transient (no persistence needed)
2. **Serverless**: Auto-scales with traffic
3. **Client-side validation**: Reduces invalid API calls
4. **Minimal dependencies**: Fast cold starts

### Potential Bottlenecks

- **Signature generation**: CPU-intensive but fast with Node.js crypto
- **Vult API response time**: Out of our control
- **Vercel cold starts**: First request may be slower (~1-2s)

---

## Security Model

### Threat Model

**Protected Against**:
- Request tampering (RSA signatures)
- MITM attacks (HTTPS required)
- Unauthorized webhook access (Basic Auth)
- Invalid currency for MOMO (server-side validation)

**Not Protected Against** (by design):
- User entering wrong amount (user responsibility)
- User not completing payment (they can retry)
- Vult API downtime (handle with error messages)

### Secrets Management

| Secret | Storage | Usage |
|--------|---------|-------|
| Private Key | Environment variable | Sign Vult API requests |
| Merchant ID | Environment variable | Identify merchant to Vult |
| Webhook Password | Environment variable | Verify webhook authenticity |

**Never**:
- Commit secrets to Git
- Log secrets to console
- Expose secrets to client

### Input Validation

All inputs are validated:

\`\`\`typescript
// Frontend
if (!amount || parseFloat(amount) <= 0) {
  return // Don't allow negative/zero amounts
}

// Backend
if (!orderId || !amount) {
  return 400  // Reject missing fields
}

if (currency !== "SLE" && paymentType === "momo") {
  return 400  // Enforce MOMO currency rule
}
\`\`\`

---

## Testing Strategy

### Manual Testing

1. **Unit Tests** (not implemented yet):
   - Order ID generation
   - Signature generation
   - MOMO code generation

2. **Integration Tests**:
   - Call each API endpoint with valid data
   - Verify responses match expected format
   - Check console logs for errors

3. **End-to-End Tests**:
   - Complete payment flow in staging
   - Verify webhook receives callback
   - Test all payment methods + currencies

### Test Cases

| Test | Input | Expected Output |
|------|-------|----------------|
| Generate Order ID | None | 2 letters + 4 digits |
| Vult Payment (SLE) | amount: 100, currency: SLE | Payment link |
| Card Payment (USD) | amount: 50, currency: USD | Payment link |
| MOMO (SLE) | amount: 25, currency: SLE | MOMO code |
| MOMO (USD) | amount: 25, currency: USD | 400 error |
| Webhook (completed) | status: completed | 200 OK, log success |
| Webhook (no auth) | No credentials | 401 Unauthorized |

---

## Extending the System

### Adding a New Payment Method

1. **Create new API route**: \`app/api/payment/new-method/route.ts\`
2. **Update payment types**: Add to \`PaymentType\` in \`lib/payment-types.ts\`
3. **Add UI option**: Update \`paymentOptions\` in \`components/payment-form.tsx\`
4. **Handle response**: Add case in \`handlePayment\` function
5. **Document**: Update README and this file

### Adding a New Currency

1. **Update type**: Add to \`Currency\` in \`lib/payment-types.ts\`
2. **Add UI button**: Add button to currency selector
3. **Update validation**: Check which payment methods support it
4. **Test**: Verify with Vult that currency is supported

### Adding Database Persistence

Currently, the system is stateless. To add persistence:

1. **Choose database**: Supabase, Neon, or other
2. **Create schema**:
   \`\`\`sql
   CREATE TABLE payments (
     id SERIAL PRIMARY KEY,
     order_id VARCHAR(6) UNIQUE,
     amount DECIMAL(10,2),
     currency VARCHAR(3),
     payment_type VARCHAR(10),
     status VARCHAR(20),
     created_at TIMESTAMP DEFAULT NOW()
   );
   \`\`\`
3. **Update API routes**: Insert on payment initiation, update on webhook
4. **Add admin dashboard**: View payment history

---

## Deployment Architecture

### Vercel Serverless

Each API route becomes a serverless function:

\`\`\`
/api/generate-order-id  → Lambda function (Node.js)
/api/payment/vult       → Lambda function (Node.js)
/api/payment/card       → Lambda function (Node.js)
/api/payment/momo       → Lambda function (Node.js)
/api/webhook            → Lambda function (Node.js)
\`\`\`

### Environment Variables

Set in Vercel Dashboard:
- Automatically injected at runtime
- Encrypted at rest
- Per-environment (production, preview, development)

### Build Process

1. Install dependencies: \`npm install\`
2. Build Next.js: \`next build\`
3. Generate static pages: \`/\` page pre-rendered
4. Deploy functions: Each API route → Lambda
5. Deploy assets: CSS, JS, images → CDN

---

## Monitoring & Debugging

### Console Logs

Every API route logs:
- Request received
- Input values (orderId, amount, currency)
- Processing steps
- External API responses
- Success/failure

### Vercel Logs

Access in Vercel Dashboard:
- Real-time logs during deployment
- Function logs (click on any function)
- Filter by severity (info, warn, error)

### Common Issues

| Issue | Log Pattern | Solution |
|-------|-------------|----------|
| Missing env var | "not configured" | Check Vercel env vars |
| Invalid signature | "401" from Vult | Verify public key sent to Vult |
| Webhook not called | No logs | Check webhook URL in Vult |
| Currency error | "only accepts SLE" | Frontend should prevent this |

---

## API Reference

### POST /api/generate-order-id

**Request**: None

**Response**:
\`\`\`json
{
  "success": true,
  "orderId": "AB1234"
}
\`\`\`

### POST /api/payment/vult

**Request**:
\`\`\`json
{
  "orderId": "AB1234",
  "amount": "100.00",
  "currency": "SLE"
}
\`\`\`

**Response**:
\`\`\`json
{
  "success": true,
  "orderId": "AB1234",
  "paymentType": "vult",
  "link": "https://vultme.io/pay/..."
}
\`\`\`

### POST /api/payment/card

Same as Vult, but type is "card".

### POST /api/payment/momo

**Request**:
\`\`\`json
{
  "orderId": "AB1234",
  "amount": "50.00",
  "currency": "SLE"
}
\`\`\`

**Response**:
\`\`\`json
{
  "success": true,
  "orderId": "AB1234",
  "paymentType": "momo",
  "code": "MOMO-AB1234-XYZW"
}
\`\`\`

### POST /api/webhook

**Request**:
\`\`\`json
{
  "orderId": "AB1234",
  "vultRequestId": "123456789",
  "status": "completed"
}
\`\`\`

**Headers**:
\`\`\`
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
\`\`\`

**Response**:
\`\`\`json
{
  "success": true,
  "message": "Webhook processed successfully"
}
\`\`\`

---

## Glossary

- **Order ID**: Unique 6-character identifier for each transaction
- **RSA Signature**: Cryptographic proof that request came from authorized merchant
- **Webhook**: HTTP callback from Vult API with payment status updates
- **MOMO**: Mobile Money payment method (Sierra Leone)
- **PSS Padding**: Probabilistic Signature Scheme (RSA security enhancement)
- **Vult**: Payment gateway provider
- **Merchant ID**: Unique identifier for Radisson Blu in Vult's system
- **Serverless Function**: Code that runs on-demand without managing servers

---

© 2025 Radisson Blu. All rights reserved.
\`\`\`

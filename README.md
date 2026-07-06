<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Card Data Emulator (Testing Only)</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root {
      --bg: #0f111a;
      --card: #171a22;
      --muted: #9aa4af;
      --primary: #6bc6ff;
      --warning: #ffcc00;
      --danger: #e74c3c;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto;
      background: linear-gradient(#0b0f1a, #0a0d14);
      color: #e8e8e8;
      min-height: 100vh;
    }
    .container {
      max-width: 900px;
      margin: 40px auto;
      padding: 0 16px;
    }
    h1 { margin: 0 0 8px; font-size: 1.8rem; }
    .badge {
      display: inline-block;
      padding: 4px 8px;
      border-radius: 999px;
      background: #2b2f3a;
      color: #ddd;
      font-size: 12px;
      margin-left: 8px;
    }
    .warning {
      background: #2b2f3a;
      border-left: 4px solid var(--warning);
      padding: 12px 14px;
      border-radius: 6px;
      margin: 14px 0 20px;
      color: #ffd166;
    }
    .grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }
    @media (max-width: 680px) {
      .grid { grid-template-columns: 1fr; }
    }
    .field {
      background: #141923;
      border: 1px solid #2a2f42;
      border-radius: 8px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    .label { font-size: 12px; color: var(--muted); }
    .value {
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas;
      font-size: 1.05rem;
      padding: 8px 10px;
      background: #0b0f1a;
      border: 1px solid #2a2f42;
      border-radius: 6px;
      display: flex;
      align-items: center;
      gap: 8px;
      color: #eaf6ff;
    }
    .value input {
      border: none;
      outline: none;
      width: 100%;
      background: transparent;
      color: inherit;
      font: inherit;
    }
    .buttons {
      display: flex;
      gap: 8px;
      align-items: center;
    }
    button {
      background: #1e90ff;
      color: white;
      border: none;
      padding: 10px 14px;
      border-radius: 6px;
      cursor: pointer;
      font-weight: 600;
    }
    button.secondary {
      background: #2a2f42;
      color: #e6e6e6;
      border: 1px solid #3a4250;
    }
    button.danger { background: #e74c3c; }
    .toggle {
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }
    .select, .input {
      padding: 8px 10px;
      border-radius: 6px;
      border: 1px solid #2a2f42;
      background: #11161f;
      color: #e9f2ff;
    }
    .row { display: flex; gap: 12px; align-items: center; flex-wrap: wrap; }
    .section-title {
      margin: 20px 0 8px;
      font-weight: 700;
      letter-spacing: .5px;
    }
    .muted { color: var(--muted); font-size: 12px; }
  </style>
</head>
<body>
  <div class="container">
    <div class="warning" aria-live="polite">
      <strong>Testing Only:</strong> This emulator generates dummy card data for UI/UX and integration testing. It does not interact with real networks or process real payments.
    </div>

    <h1>Card Data Emulator</h1>
    <span class="badge">Demo / Testing</span>

    <div class="grid" style="margin-top:6px;">
      <!-- Card Number -->
      <div class="field" id="field-cardNumber">
        <span class="label">Card Number (Test PAN)</span>
        <div class="value" id="displayCardNumber">
          <span id="cardNumberMasked">•••• •••• •••• ••••</span>
          <button class="secondary" onclick="copyField('cardNumber')">Copy</button>
          <button class="secondary" onclick="toggleMask('cardNumber')">Show</button>
        </div>
      </div>

      <!-- Expiry -->
      <div class="field" id="field-expiry">
        <span class="label">Expiry (MM/YY)</span>
        <div class="value" id="displayExpiry">
          <span id="expiryMasked">••/••</span>
          <button class="secondary" onclick="copyField('expiry')">Copy</button>
          <button class="secondary" onclick="toggleMask('expiry')">Show</button>
        </div>
      </div>

      <!-- CVV -->
      <div class="field" id="field-cvv">
        <span class="label">CVV</span>
        <div class="value" id="displayCVV">
          <span id="cvvMasked">•••</span>
          <button class="secondary" onclick="copyField('cvv')">Copy</button>
          <button class="secondary" onclick="toggleMask('cvv')">Show</button>
        </div>
      </div>

      <!-- Cardholder Name -->
      <div class="field" id="field-name">
        <span class="label">Cardholder Name</span>
        <div class="value" id="displayName">
          <span id="name">Test User</span>
          <button class="secondary" onclick="copyField('name')">Copy</button>
        </div>
      </div>

      <!-- Billing Address -->
      <div class="field" id="field-address" style="grid-column: span 2;">
        <span class="label">Billing Address</span>
        <div class="value" id="displayAddress" style="flex-direction:column; align-items: flex-start; padding:8px;">
          <span id="addressLine1">123 Testing Ave</span>
          <span id="addressLine2">Suite 400, Test City, TC 12345</span>
          <button class="secondary" onclick="copyField('address')">Copy</button>
        </div>
      </div>
    </div>

    <div class="section-title">Test Scenarios</div>
    <div class="row" aria-label="Test Scenarios">
      <select id="scenario" class="select" title="Test scenario">
        <option value="Approved">Approved</option>
        <option value="Declined">Declined</option>
        <option value="3DS">3DS Required</option>
      </select>
      <button onclick="generateNewCard()">Generate New Card</button>
    </div>

    <div style="margin-top:16px;" class="row" aria-label="Individual field copying">
      <span class="muted">Tip: Use Copy buttons to copy each field. All data is dummy for testing only.</span>
    </div>

  </div>

  <script>
    // Test PAN ranges (dummy examples that pass Luhn when generated)
    const testPANDefaults = [
      "4242424242424242", // Visa test  
      "4111111111111111", // Visa test  
      "5555555555554444", // MasterCard test  
      "378282246310005"    // Amex test (15 digits) - will adapt to 16 if needed  
    ];

    // Utilities  
    function luhnCheck(num) {
      let sum = 0;
      let shouldDouble = false;
      for (let i = num.length - 1; i >= 0; i--) {
        let digit = parseInt(num.charAt(i), 10);
        if (shouldDouble) {
          digit *= 2;
          if (digit > 9) digit -= 9;
        }
        sum += digit;
        shouldDouble = !shouldDouble;
      }
      return sum % 10 === 0;
    }

    function generateLuhnNumber(length = 16) {
      // Generate prefix from a safe test range  
      const prefixes = [
        "4", // Visa  
        "51", "52", "53", "54", "55" // MasterCard family  
      ];
      const prefix = prefixes[Math.floor(Math.random() * prefixes.length)];
      // Ensure we have the right length  
      let number = prefix;
      while (number.length < length - 1) {
        number += Math.floor(Math.random() * 10).toString();
      }
      // Calculate last digit to satisfy Luhn  
      // Compute for all digits except last, then find last digit that makes it valid  
      const sumParts = number.split("").map(d => parseInt(d, 10));
      // Append a placeholder last digit  
      for (let last = 0; last <= 9; last++) {
        const candidate = number + last.toString();
        if (luhnCheck(candidate)) return candidate;
      }
      // Fallback (shouldn't happen)
      return number + "0";
    }

    function formatPAN(pan) {
      // 4-4-4-4 grouping  
      return pan.replace(/(\d{4})(?=\d)/g, "$1 ").trim();
    }

    function pad(n) {
      return n.toString().padStart(2, "0");
    }

    function futureExpiryDate() {
      const now = new Date();
      const year = now.getFullYear() % 100;
      const month = now.getMonth() + 1;
      // Pick a future date 3-36 months ahead  
      const addMonths = Math.floor(Math.random() * 36) + 3;
      let expMonth = month + addMonths;
      let expYear = year;
      expYear += Math.floor((expMonth - 1) / 12);
      expMonth = ((expMonth - 1) % 12) + 1;
      return pad(expMonth) + "/" + pad(expYear);
    }

    // UI state  
    let masked = { cardNumber: true, expiry: true, cvv: true };

    function renderCardCard(card) {
      // Update all fields in UI  
      document.getElementById("cardNumberMasked").textContent = masked.cardNumber ? "•••• •••• •••• ••••" : formatPAN(card.pan);
      document.getElementById("displayCardNumber").querySelector("button[onclick^='copyField']").setAttribute("aria-label", "Copy Card Number");
      document.getElementById("expiryMasked").textContent = masked.expiry ? "••/••" : card.expiry;
      document.getElementById("cvvMasked").textContent = masked.cvv ? "•••" : card.cvv;
      document.getElementById("name").textContent = card.name;
      document.getElementById("addressLine1").textContent = card.address1;
      document.getElementById("addressLine2").textContent = card.address2;
    }

    // Initialize fields  
    function generateCardData() {
      const pan = generateLuhnNumber(16);
      const expiry = futureExpiryDate();
      const cvv = (Math.floor(Math.random() * 900) + 100).toString(); // 3-digit  
      const name = "Test User";
      const address1 = "123 Testing Ave";
      const address2 = "Suite 400, Test City, TC 12345";
      return { pan, expiry, cvv, name, address1, address2 };
    }

    function setDisplayFromCard(card) {
      // Store in hidden elements for copying  
      window._currentCard = card;
      // Display masked by default  
      renderCardCard(card);
      // Update the visible name/address fields  
      document.getElementById("name").textContent = card.name;
      document.getElementById("addressLine1").textContent = card.address1;
      document.getElementById("addressLine2").textContent = card.address2;
      // Update masked displays  
      document.getElementById("cardNumberMasked").textContent = masked.cardNumber ? "•••• •••• •••• ••••" : formatPAN(card.pan);
      document.getElementById("expiryMasked").textContent = masked.expiry ? "••/••" : card.expiry;
      document.getElementById("cvvMasked").textContent = masked.cvv ? "•••" : card.cvv;
    }

    // Copy helper  
    function copyField(field) {
      const card = window._currentCard;
      if (!card) return;
      let text = "";
      if (field === "cardNumber") text = card.pan;
      else if (field === "expiry") text = card.expiry;
      else if (field === "cvv") text = card.cvv;
      else if (field === "name") text = "Test User";
      else if (field === "address") text = "123 Testing Ave, Suite 400, Test City, TC 12345";
      navigator.clipboard.writeText(text).catch(() => {
        // Fallback  
        const ta = document.createElement("textarea");
        ta.value = text;
        document.body.appendChild(ta);
        ta.select();
        document.execCommand("copy");
        document.body.removeChild(ta);
      });
    }

    function toggleMask(target) {
      masked[target] = !masked[target];
      // Re-render  
      const c = window._currentCard;
      if (!c) return;
      document.getElement

# Payment Security Checklist for Small Businesses

*Protect your business and your customers from fraud, breaches, and compliance issues*

---

## Why This Matters

- **Data breaches cost small businesses an average of $120,000**
- **60% of small businesses close within 6 months of a cyber attack**
- **PCI non-compliance can result in fines up to $100,000/month**

Payment security isn't just about avoiding fraud — it's about protecting your business, your reputation, and your customers.

---

## The Checklist

### 🔒 PCI Compliance (Required)

PCI DSS (Payment Card Industry Data Security Standard) compliance is mandatory for any business that accepts card payments.

- [ ] **Complete annual PCI Self-Assessment Questionnaire (SAQ)**
  - Most small businesses use SAQ A (e-commerce) or SAQ B/B-IP (terminals)
  - Your processor should provide access to the SAQ portal

- [ ] **Maintain PCI compliance certificate**
  - Keep it on file; some processors charge non-compliance fees if expired

- [ ] **Never store full card numbers**
  - Don't write them down, save in spreadsheets, or keep paper copies
  - If you need to store card info, use a PCI-compliant vault (your processor can provide)

- [ ] **Use only PCI-approved equipment**
  - Terminals and POS systems must be on the PCI PTS approved list
  - Check: [pcisecuritystandards.org](https://www.pcisecuritystandards.org)

---

### 🖥️ Terminal & POS Security

- [ ] **Keep terminals updated**
  - Install firmware updates when prompted
  - Old software = known vulnerabilities

- [ ] **Use EMV chip readers**
  - Chip transactions are far more secure than swipe
  - If you're still swipe-only, upgrade immediately

- [ ] **Enable contactless / NFC payments**
  - Apple Pay, Google Pay, and tap-to-pay are tokenized and secure

- [ ] **Secure physical access to terminals**
  - Don't leave terminals unattended in public areas
  - Check for skimming devices regularly (especially gas stations, ATMs)

- [ ] **Use a dedicated network for payment devices**
  - Don't run POS on the same WiFi as guest internet
  - Segment your network if possible

---

### 🔑 Password & Access Security

- [ ] **Change default passwords on all devices**
  - Terminals, routers, POS systems — all of them
  - Default passwords are publicly known

- [ ] **Use strong, unique passwords**
  - 12+ characters, mix of letters/numbers/symbols
  - Don't reuse passwords across systems

- [ ] **Enable two-factor authentication (2FA)**
  - On processor portals, POS admin accounts, and business banking

- [ ] **Limit access to payment systems**
  - Only employees who need access should have it
  - Remove access immediately when employees leave

- [ ] **Create individual logins for employees**
  - Don't share a single POS login across all staff
  - Individual logins = accountability + audit trail

---

### 🌐 Network Security

- [ ] **Use a firewall**
  - Between your payment network and the internet
  - Many business routers have built-in firewalls — make sure it's enabled

- [ ] **Use encrypted connections (HTTPS / TLS)**
  - Your terminal should connect to processor via encrypted channel
  - If using e-commerce, SSL certificate is mandatory

- [ ] **Secure your WiFi**
  - WPA3 or WPA2 encryption (not WEP)
  - Strong password, hidden SSID if possible
  - Separate network for POS vs. customers/guests

- [ ] **Keep router firmware updated**
  - Routers are a common attack vector
  - Check for updates quarterly

---

### 👀 Fraud Prevention (Card-Present)

- [ ] **Check ID for large transactions**
  - Especially if customer seems nervous or rushed

- [ ] **Watch for skimming/tampering on terminals**
  - Loose parts, unusual attachments, anything that doesn't look right
  - Train staff to inspect daily

- [ ] **Be cautious with manual entry transactions**
  - Keyed-in card numbers have higher fraud risk
  - If card can't be read, ask for another form of payment

- [ ] **Use AVS (Address Verification) for keyed transactions**
  - Verifies billing address matches card on file

---

### 🌐 Fraud Prevention (E-Commerce / Card-Not-Present)

- [ ] **Use CVV verification**
  - Require the 3-digit code on every transaction

- [ ] **Enable Address Verification Service (AVS)**
  - Decline transactions where address doesn't match

- [ ] **Use 3D Secure (Verified by Visa / Mastercard SecureCode)**
  - Adds extra authentication layer
  - Shifts liability for fraud to the card issuer

- [ ] **Set velocity limits**
  - Flag multiple transactions from same card/IP in short time

- [ ] **Review orders before shipping high-value items**
  - Look for red flags: new customer, mismatched addresses, rushed shipping

---

### 📋 Policies & Training

- [ ] **Train employees on security basics**
  - Recognizing phishing emails
  - Not sharing passwords
  - Reporting suspicious activity

- [ ] **Create an incident response plan**
  - Who to contact if a breach is suspected
  - Steps to contain and report

- [ ] **Document your security practices**
  - Required for PCI compliance
  - Useful for insurance claims if something happens

- [ ] **Review vendor security**
  - Is your POS provider PCI compliant?
  - Does your web host have security certifications?

---

### 🚨 Signs of a Breach

Watch for these red flags:

- Unusual transactions you don't recognize
- Customers reporting fraudulent charges
- POS system acting strangely or slowing down
- Unexpected software or files on your systems
- Alerts from your processor about suspicious activity

**If you suspect a breach:**
1. Disconnect affected systems from the network
2. Contact your processor immediately
3. Document everything
4. Consult a security professional
5. Notify affected customers if required by law

---

## Quick Reference Card

| Area | Key Action |
|------|------------|
| PCI Compliance | Complete SAQ annually |
| Terminals | EMV chip + contactless enabled |
| Passwords | Strong + unique + 2FA |
| Network | Firewall + encrypted + segmented |
| Fraud (in-person) | Check ID + inspect terminals |
| Fraud (online) | CVV + AVS + 3D Secure |
| Staff | Train on security + phishing |

---

## Need a Security Review?

**[Your Name]** offers free payment security consultations for local businesses.

I can help you:
- Assess your current security posture
- Identify vulnerabilities
- Upgrade to compliant equipment
- Set up secure payment processing

📞 [Your Phone]  
📧 [Your Email]  
🌐 [Your Website]

---

*© [Year] [Your Company]. This guide is for educational purposes only. For specific security or compliance questions, consult with a qualified professional.*

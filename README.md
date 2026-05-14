# Macrolight — Legal Documents

This folder contains the legal documents required for the **Macrolight** iOS app launch on the App Store.

**Version:** 1.0
**Last updated:** 2026-05-06

---

## File Inventory

| File | Language | Document Type | Primary Audience |
|---|---|---|---|
| `privacy-policy-tr.md` | Türkçe | Gizlilik Politikası + KVKK Aydınlatma | Türkiye kullanıcıları (KVKK) |
| `privacy-policy-en.md` | English | Privacy Policy (GDPR-compliant) | EU/EEA + Global users |
| `terms-of-service-tr.md` | Türkçe | Kullanım Koşulları | Türkiye kullanıcıları |
| `terms-of-service-en.md` | English | Terms of Service | EU/EEA + Global users |
| `eula-tr.md` | Türkçe | Son Kullanıcı Lisans Sözleşmesi | iOS son kullanıcıları (TR) |
| `eula-en.md` | English | End User License Agreement | iOS end users (Global) |

---

## Canonical Document Per Region

| User Region | Privacy | Terms | EULA |
|---|---|---|---|
| 🇹🇷 Türkiye | `privacy-policy-tr.md` | `terms-of-service-tr.md` | `eula-tr.md` |
| 🇪🇺 EU/EEA | `privacy-policy-en.md` | `terms-of-service-en.md` | `eula-en.md` |
| 🌍 All other countries | `privacy-policy-en.md` | `terms-of-service-en.md` | `eula-en.md` |

The App should detect the user's locale and display the corresponding language version. If the user's language is neither Turkish nor English, fall back to English.

---

## Recommended Public URLs

You should host these documents at stable, publicly accessible URLs (App Store Connect requires a public privacy URL).

```
https://macrolight.app/privacy        → Auto-detect locale, redirect to /privacy/tr or /privacy/en
https://macrolight.app/privacy/tr     → privacy-policy-tr.md (rendered as HTML)
https://macrolight.app/privacy/en     → privacy-policy-en.md
https://macrolight.app/terms          → Auto-detect locale
https://macrolight.app/terms/tr       → terms-of-service-tr.md
https://macrolight.app/terms/en       → terms-of-service-en.md
https://macrolight.app/eula           → Auto-detect locale
https://macrolight.app/eula/tr        → eula-tr.md
https://macrolight.app/eula/en        → eula-en.md
```

In **App Store Connect**, the Privacy Policy URL field must point to the live HTML version, not the Markdown file in this repo.

---

## Deployment Recommendations

### Option A — Vercel (Recommended)
1. Create a small Next.js or static site project
2. Convert the Markdown files to MDX/HTML pages
3. Deploy with one command (`vercel deploy`)
4. Add `macrolight.app` as a custom domain — Vercel handles SSL automatically

### Option B — GitHub Pages (Free, simpler)
1. Create a public repository (e.g., `macrolight/legal`)
2. Add a Jekyll or simple static-site config
3. Enable GitHub Pages in repository settings
4. Add a custom domain (`macrolight.app` or `legal.macrolight.app`)

### Option C — Cloudflare Pages
- Similar to Vercel, free tier sufficient, free SSL

In any deployment, ensure:
- ✅ HTTPS is enforced
- ✅ Documents are publicly accessible (no login wall)
- ✅ The URL is stable (avoid path changes after submission to App Store)
- ✅ Both `tr` and `en` versions are reachable
- ✅ A version history is kept (e.g., commits in this repo)

---

## App Store Connect Setup

In App Store Connect, set:

- **Privacy Policy URL:** `https://macrolight.app/privacy`
- **EULA:** Either use Apple's Standard EULA OR upload our custom EULA at `https://macrolight.app/eula` (Apple allows custom EULAs as long as they meet minimum standards)
- **App Privacy Details:** Configure per the **Privacy Nutrition Labels Mapping** section in `privacy-policy-en.md` § 13

In the App's **Settings** screen, link to:
- Terms of Service
- Privacy Policy
- EULA (optional but recommended)

---

## Things You Should Update Before Going Live

The following items were filled in based on the brief but you should review/confirm:

| Item | Current Value | Action |
|---|---|---|
| Domain | `macrolight.app` | **Register the domain** (check availability — `.app` is a valid TLD operated by Google) |
| Email | `support@macrolight.app` | Set up the mailbox (Google Workspace, Fastmail, Resend etc.) so it actually works before publication |
| Postal address | "Available on request" | If you want to be more transparent, add a real address (or use a P.O. Box) — KVKK doesn't strictly require a public postal address but transparency is positive |
| Account-deletion data retention | **30 days** | Confirm 30 days matches your Supabase backup retention configuration. Could be 14, 30, or 90 days depending on your operational preference. |
| Server log retention | **90 days** | Confirm with Supabase / your logging provider |
| Subscription prices | ₺149.99 / ₺1199.99 | Confirm matches App Store Connect IAP product configuration |
| Free trial duration | 7 days | Confirm matches IAP setup |
| Apple "Family Sharing" enablement | Currently asserted in EULA | Confirm Family Sharing is enabled on the App Store Connect listing — if not, remove that line from the EULA |

---

## Judgment Calls Made During Drafting

I had to make a few decisions in the absence of more specific input. Review these and adjust if needed:

1. **30-day data retention** post-deletion — chosen as a conservative middle ground. KVKK and GDPR don't mandate a specific period for deletion; 30 days is a common industry practice that allows for legitimate dispute resolution. Could shorten to 14 days for a more privacy-forward stance, or extend to 90 days for operational safety.

2. **90-day security log retention** — common practice; aligns with PCI-DSS guidance even though we don't process card data.

3. **Liability cap = 12 months of subscription fees paid to Apple** — standard in consumer SaaS contracts. Mandatory consumer protection laws still override this.

4. **Governing law: Türkiye, jurisdiction: Istanbul** — matches your location. Note that for EU consumers, mandatory local consumer-protection law overrides this; this is properly disclaimed in both Terms and EULA.

5. **Age limit: 13 (or 16 in EU)** — matches Apple App Store rules (13+) and GDPR Article 8 default. Keep the App Store age rating at 4+ if no objectionable content; require 13+ for account registration via age gate.

6. **No physical postal address** — listed as "available on request". You can add a real address if you want stronger transparency / KVKK compliance posture.

7. **Apple's standard EULA replaced by custom EULA** — chose custom for the stronger medical-disclaimer language. Apple permits this provided minimum standards are met (auto-renewal language, third-party-beneficiary clause for Apple, etc.). All required clauses are included.

8. **Health data classified as special-category data** — this is the legally correct classification under both GDPR Art. 9 and KVKK Art. 6. Explicit consent flow is therefore required at first use of weight/height/calorie features. **Implement a clear consent dialog in the App before reading or accepting these inputs**.

9. **AI provider data retention: "transient, not retained per Google policy"** — based on Google Gemini API's published terms (paid API tier; outputs are not used for training and inputs are not retained beyond the request). If you use the free / preview tier, Google may retain data — verify your tier.

10. **Resend, Fly.io, RapidAPI included as sub-processors** — these are listed because they are technically data processors. If you want, you can publish a separate "Sub-processor List" page that updates over time.

---

## Next Steps Checklist

Before submitting Macrolight to the App Store:

- [ ] **Register `macrolight.app`** domain (check availability)
- [ ] **Set up `support@macrolight.app`** mailbox (forwarding or full inbox)
- [ ] **Choose deployment platform** (Vercel / GitHub Pages / Cloudflare Pages)
- [ ] **Convert Markdown to HTML** with locale-aware routing
- [ ] **Verify all live URLs** return 200 OK over HTTPS
- [ ] **Review and confirm "judgment calls" above**, edit documents accordingly
- [ ] **Implement KVKK explicit-consent dialog** in the App before collecting health data (weight, height, body composition, calorie goal)
- [ ] **Implement age gate** (13+ confirmation) at registration
- [ ] **Implement "Delete Account" flow** in-app per § 10 of Terms / § 8 of Privacy Policy
- [ ] **Configure App Store Connect Privacy Nutrition Labels** to match § 13/14 of the Privacy Policy
- [ ] **Add Privacy Policy URL** to App Store Connect
- [ ] **Decide on EULA route**: Apple standard EULA OR custom EULA URL in App Store Connect
- [ ] **Add in-app links** to Terms / Privacy / EULA from Settings
- [ ] **Notify users** of any future material changes via in-app banner + email (Resend)
- [ ] **Consider VERBİS registration** — depending on data volumes, you may need to register with the KVKK VERBİS system. Sole proprietors with annual revenue below the threshold are typically exempt; verify your specific obligation with a Turkish data-protection attorney.
- [ ] **Consider professional legal review** — these documents are well-drafted and production-ready, but for a sole-proprietor business launching a health-adjacent product, a one-time review by a Turkish lawyer (~₺5000–₺15000) is worthwhile insurance.

---

## Versioning

These documents are versioned. Future updates should:

1. Increment the version number (1.0 → 1.1 for minor edits, 2.0 for material changes)
2. Update the "Last updated" date
3. Keep the previous version accessible at a versioned URL (e.g., `/privacy/v1.0`)
4. Notify existing users via email and in-app banner of material changes
5. For material changes affecting consent (e.g., new sub-processors, expanded data collection), re-prompt for consent

---

## Contact

For questions about these legal documents, contact the document maintainer at **support@macrolight.app**.

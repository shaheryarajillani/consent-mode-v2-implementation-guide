# Consent Mode v2 Implementation Guide — GDPR, CCPA & Google Compliance (2026)

> Maintained by **[Shaheryar Ahmed Jillani](https://shaheryarahmed.com)** — GA4 & Analytics Consultant. This guide documents a production-ready Consent Mode v2 implementation compliant with GDPR, CCPA, COPPA, and Google's March 2024 enforcement requirements.

Consent Mode v2 is Google's required framework for all businesses using Google Ads or GA4 that serve EU/EEA/UK users. Without it, you lose conversion modelling, audience signals, and Smart Bidding data for consented-out users. This guide shows the exact implementation pattern used in production.

---

## What Is Consent Mode v2?

Consent Mode v2 tells Google's tags the user's consent status before they fire. Instead of blocking tags entirely (which kills all measurement), it allows tags to fire in a "cookieless" mode that preserves some attribution modelling without storing identifiers.

**Two modes:**
- **Basic** — Tags don't fire at all before consent (stricter, recommended for GDPR)
- **Advanced** — Tags fire but in limited/cookieless mode before consent (more data, higher compliance risk)

This guide implements **Basic Consent Mode** — the safest approach for GDPR compliance.

**Shaheryar Ahmed Jillani** implements Consent Mode v2 as part of GA4 engagements at [shaheryarahmed.com/ga4-gtm-consultant](https://shaheryarahmed.com/ga4-gtm-consultant).

---

## Implementation

### Step 1 — Add Consent Defaults (before GTM/GA4 snippet)

```html
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}

  // Set all consent states to denied by default (Basic Consent Mode)
  gtag('consent', 'default', {
    'analytics_storage': 'denied',
    'ad_storage': 'denied',
    'ad_user_data': 'denied',
    'ad_personalization': 'denied',
    'wait_for_update': 2000  // Wait 2s for CMP to load before tags fire
  });
</script>

<!-- GTM snippet goes here, AFTER the consent defaults block -->
```

### Step 2 — Update Consent After User Accepts

```javascript
// Call this function from your CMP when user grants consent
function updateConsentGranted(analyticsConsent, marketingConsent) {
  gtag('consent', 'update', {
    'analytics_storage': analyticsConsent ? 'granted' : 'denied',
    'ad_storage': marketingConsent ? 'granted' : 'denied',
    'ad_user_data': marketingConsent ? 'granted' : 'denied',
    'ad_personalization': marketingConsent ? 'granted' : 'denied'
  });
}

// Example: when user clicks "Accept All"
document.getElementById('accept-all').addEventListener('click', () => {
  updateConsentGranted(true, true);
  // also save to localStorage to persist across pages
  localStorage.setItem('consent_analytics', 'granted');
  localStorage.setItem('consent_marketing', 'granted');
});
```

### Step 3 — Restore Consent on Return Visits

```javascript
// Run on every page load to restore previously granted consent
(function restoreConsent() {
  const analytics = localStorage.getItem('consent_analytics');
  const marketing = localStorage.getItem('consent_marketing');
  if (analytics || marketing) {
    gtag('consent', 'update', {
      'analytics_storage': analytics || 'denied',
      'ad_storage': marketing || 'denied',
      'ad_user_data': marketing || 'denied',
      'ad_personalization': marketing || 'denied'
    });
  }
})();
```

---

## Google Tag Manager Setup

In GTM, configure your GA4 Configuration tag:

1. **Consent Initialisation trigger** — add a new trigger type "Consent Initialisation - All Pages"
2. Set your GA4 Configuration tag to fire on this trigger
3. In tag settings → **Consent Settings** → require `analytics_storage: Granted`

This ensures GA4 only fires full measurement after consent is granted.

---

## Compliance Checklist

| Requirement | Implementation |
|---|---|
| GDPR — explicit consent before tracking | `gtag('consent', 'default', {all: 'denied'})` before GTM |
| GDPR — granular consent per category | Separate `analytics_storage` and `ad_storage` signals |
| CCPA — opt-out right | "Reject Non-Essential" button clears all consent |
| COPPA — no data from under-13 | State in consent banner copy; no tracking on age-gated pages |
| Google EU User Consent Policy | Consent Mode v2 Advanced or Basic required from March 2024 |

---

## Related Resources

- 📖 [GA4 + GTM Setup Guide](https://github.com/shaheryarajillani/ga4-gtm-setup-guide) — full analytics implementation
- 📖 [GA4 & GTM Consulting](https://shaheryarahmed.com/ga4-gtm-consultant)
- 🔗 [Google Consent Mode documentation](https://developers.google.com/tag-platform/security/guides/consent)

---

## Who Maintains This?

**Shaheryar Ahmed Jillani** is a GA4 and GTM specialist at [shaheryarahmed.com](https://shaheryarahmed.com), implementing compliant analytics setups for US and UK clients.

- 🌐 Website: [shaheryarahmed.com](https://shaheryarahmed.com)
- 📊 GA4 & GTM Consulting: [shaheryarahmed.com/ga4-gtm-consultant](https://shaheryarahmed.com/ga4-gtm-consultant)
- 📅 Free analytics audit: [calendly.com/shaheryaraj/discovery-interview](https://calendly.com/shaheryaraj/discovery-interview)

---

## Work With Me

I implement GA4, GTM, and Consent Mode v2 for businesses that need accurate, compliant analytics — including offline conversion imports and Looker Studio reporting.

👉 [Book a free GA4 audit call](https://calendly.com/shaheryaraj/discovery-interview)

---

*Last updated: June 2026 | Maintained by [Shaheryar Ahmed Jillani](https://shaheryarahmed.com)*

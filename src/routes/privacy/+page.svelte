<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | PSI to Bar Converter</title>
  <meta name="description" content="Learn how the PSI to Bar Converter protects your privacy with a fully client-side, no-data-collection approach." />
  <meta property="og:title" content="Privacy Policy | PSI to Bar Converter" />
  <meta property="og:description" content="Learn how the PSI to Bar Converter protects your privacy with a fully client-side, no-data-collection approach." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>
    
    <p class="post-meta">Effective Date: April 13, 2026</p>
    
    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>PSI to Bar Converter</strong>, a simple, accurate, and fully client-side web utility. This Privacy Policy explains how we handle your information when you use our tool. We are strongly committed to protecting your privacy and operate on a strict <strong>privacy-first principle</strong>.</p>
    
    <p>Because the converter runs entirely in your web browser, <strong>we do not collect, store, transmit, or process any personal data or user input</strong>. All calculations and conversions happen locally on your device. This policy is designed to be transparent so you can use the tool with complete confidence.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>The PSI to Bar Converter is designed to function without gathering any information from you. We do not collect:</p>
    <ul>
      <li><strong>Personal Identifiable Information (PII)</strong> such as names, email addresses, or any contact details.</li>
      <li><strong>Usage Data</strong> including IP addresses, browser type, device information, or location.</li>
      <li><strong>Input Data</strong> — any PSI or Bar values you enter are processed locally and never leave your browser.</li>
      <li><strong>Analytics or Tracking Data</strong> — we do not use cookies, Google Analytics, pixels, or any tracking technologies.</li>
    </ul>
    <p>All operations are <strong>stateless and client-side</strong>. Your entered values remain on your device only.</p>

    <h2>3. How the Tool Works</h2>
    <p>When you use the PSI to Bar Converter:</p>
    <ul>
      <li>You type values into the input fields directly in your browser.</li>
      <li>Real-time conversion calculations are performed using JavaScript locally on your device.</li>
      <li>No data is sent to any server, including ours.</li>
      <li>Copying results to clipboard and changing precision settings also occur entirely in your browser.</li>
    </ul>
    <p>This architecture ensures <strong>maximum privacy and security</strong>, making the tool suitable even for sensitive professional or industrial use.</p>

    <h2>4. Third-Party Services</h2>
    <p>We do not integrate any third-party services that collect user data. The only external resources used are Bootstrap CSS loaded from a public CDN for styling. These CDNs do not track individual users on our site. No advertising networks or analytics providers are used.</p>

    <h2>5. Cookies and Tracking Technologies</h2>
    <p>The PSI to Bar Converter <strong>does not use any cookies</strong> or tracking technologies. Your session is completely stateless, and no information is stored beyond the current browser tab.</p>

    <h2>6. Data Security</h2>
    <p>Since we do not collect or store any data, there is no risk of data breach from our side. We recommend that you follow standard security practices such as using up-to-date browsers and avoiding public computers when entering sensitive pressure values.</p>

    <h2>7. Children’s Privacy</h2>
    <p>Our tool is not directed at children under the age of 13. We do not knowingly collect any information from children.</p>

    <h2>8. International Users</h2>
    <p>The converter is fully compliant with major privacy regulations including <strong>GDPR</strong> and <strong>CCPA</strong> by default, as no personal data is collected or processed.</p>

    <h2>9. Changes to This Privacy Policy</h2>
    <p>We may update this Privacy Policy occasionally. Any changes will be posted on this page with an updated effective date. We encourage you to review it periodically.</p>

    <h2>10. Contact Us</h2>
    <p>If you have any questions about this Privacy Policy, please feel free to contact us through the GitHub repository linked on the main page.</p>

    <p class="italic-note">By using the PSI to Bar Converter, you agree to this Privacy Policy. Your privacy and data security remain our top priority.</p>
  </article>
</div>

<style>
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--accent-secondary);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--accent-secondary);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--secondary-bg);
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: var(--text-primary);
    margin-bottom: 1.25rem;
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
    color: var(--text-primary);
  }
  .prose ul li::marker {
    color: var(--accent-primary);
  }
  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>
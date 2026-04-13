<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | PSI to Bar Converter</title>
  <meta name="description" content="Read the Terms and Conditions for using the PSI to Bar Converter web utility." />
  <meta property="og:title" content="Terms and Conditions | PSI to Bar Converter" />
  <meta property="og:description" content="Read the Terms and Conditions for using the PSI to Bar Converter web utility." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>
    
    <p class="post-meta">Effective Date: April 13, 2026</p>
    
    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>PSI to Bar Converter</strong> ("the Tool"), a free, client-side web utility for accurate pressure unit conversion. These Terms and Conditions govern your use of the Tool. By accessing or using the Tool, you agree to be bound by these terms. If you do not agree, please do not use the Tool.</p>

    <h2>2. Description of Service</h2>
    <p>The PSI to Bar Converter is a lightweight, fully browser-based tool that provides live bidirectional conversion between PSI and Bar with high precision. All calculations occur locally in your browser. The Tool is provided free of charge and "as is" without any warranties.</p>

    <h2>3. Acceptable Use</h2>
    <p>You may use the Tool for personal, professional, or commercial purposes. You agree not to misuse the Tool, attempt to reverse-engineer it, or use it in any way that could harm its availability or performance. You are responsible for the accuracy of any pressure values you apply based on the Tool’s output.</p>

    <h2>4. No Data Collection</h2>
    <p>The Tool is completely client-side and stateless. We do not collect, store, or process any user data. All inputs and calculations remain on your device. This design ensures maximum privacy but also means we cannot recover any lost data if you close the browser tab.</p>

    <h2>5. Accuracy and Disclaimer</h2>
    <p>While we strive for the highest mathematical accuracy using precise conversion constants, the Tool is provided for informational purposes only. <strong>We make no guarantees</strong> regarding the accuracy, reliability, or suitability of the results for any specific application. Pressure settings can be affected by temperature, altitude, gauge calibration, and other real-world factors. Always verify final pressure with a calibrated physical gauge.</p>
    
    <p><em>Users assume full responsibility</em> for any decisions or actions taken based on the Tool’s output.</p>

    <h2>6. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we shall not be liable for any direct, indirect, incidental, or consequential damages arising from your use of the Tool, including but not limited to equipment damage, safety incidents, or financial loss.</p>

    <h2>7. Intellectual Property</h2>
    <p>The design, layout, and code of the Tool are protected by copyright. You may not copy, modify, or redistribute the Tool without prior written permission, except for personal, non-commercial use.</p>

    <h2>8. Changes to Terms</h2>
    <p>We reserve the right to update these Terms and Conditions at any time. Continued use of the Tool after changes are posted constitutes your acceptance of the new terms.</p>

    <h2>9. Governing Law</h2>
    <p>These Terms are governed by the laws of the jurisdiction where the Tool is hosted. Any disputes shall be resolved in the appropriate courts of that jurisdiction.</p>

    <h2>10. Contact</h2>
    <p>If you have any questions about these Terms and Conditions, please reach out via the GitHub repository associated with this project.</p>

    <p class="italic-note">Thank you for using the PSI to Bar Converter responsibly. Your trust and safety are important to us.</p>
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



  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>
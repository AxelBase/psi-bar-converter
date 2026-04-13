<script>
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';
  
  let psi = '';
  let bar = '';
  let highPrecision = false;

  const PSI_TO_BAR = 0.0689475729317832;
  const BAR_TO_PSI = 14.503773773022;

  function updateFromPsi() {
    if (psi === '' || isNaN(Number(psi))) { bar = ''; return; }
    const value = Number(psi) * PSI_TO_BAR;
    bar = value.toFixed(highPrecision ? 17 : 2);
  }

  function updateFromBar() {
    if (bar === '' || isNaN(Number(bar))) { psi = ''; return; }
    const value = Number(bar) * BAR_TO_PSI;
    psi = value.toFixed(highPrecision ? 13 : 2);
  }

  function togglePrecision() {
    highPrecision = !highPrecision;
    if (psi !== '') updateFromPsi();
    if (bar !== '') updateFromBar();
  }

  async function copyToClipboard(value, unit) {
    if (!value) return;
    try {
      await navigator.clipboard.writeText(value);
      const btn = document.getElementById(`copy-${unit}`);
      if (btn) {
        const originalText = btn.innerHTML;
        btn.innerHTML = '✓ Copied';
        setTimeout(() => { btn.innerHTML = originalText; }, 1500);
      }
    } catch (err) { console.error(err); }
  }
</script>

<svelte:head>
  <title>PSI to Bar Converter - Accurate Live Bidirectional Conversion</title>
  <meta name="description" content="Free, fast, and private PSI to Bar converter with live bidirectional updates. Supports 2-decimal simple mode and full 17/13 decimal high precision. Perfect for mechanics, engineers, divers, and HVAC technicians." />
  <meta name="keywords" content="PSI to Bar, Bar to PSI, pressure converter, tire pressure converter, live converter, high precision conversion" />
  
  <!-- Open Graph / Social -->
  <meta property="og:title" content="PSI to Bar Converter - Accurate Live Bidirectional Conversion" />
  <meta property="og:description" content="Instant, precise PSI ↔ Bar conversion with dual precision modes. Fully private and client-side. Ideal for automotive, industrial, and diving applications." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="{base}/" />
  
  <!-- Twitter -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="PSI to Bar Converter - Accurate Live Bidirectional Conversion" />
  <meta name="twitter:description" content="Live PSI to Bar converter with high precision and instant updates. 100% private - runs in your browser." />
</svelte:head>

<section id="home" class="py-5" in:fly={{ y: 30, duration: 800 }}>
  <div class="container">
    <div class="text-center mb-5">
      <h1 class="display-5 fw-bold mb-3" style="color: var(--brand-primary)">
        Precision PSI ↔ Bar Converter
      </h1>
      <p class="text-muted mx-auto" style="max-width: 600px;">
        A smooth, bubbly, and high-precision tool for industrial and scientific calculations.
      </p>
    </div>

    <div class="row justify-content-center">
      <div class="col-lg-6">
        <div class="card card-bubbly p-4 p-md-5">
          
          <div class="d-flex justify-content-end mb-4">
            <button on:click={togglePrecision} class="precision-btn {highPrecision ? 'active' : ''}">
              {highPrecision ? '🔬 High Precision' : '⚡ Standard'}
            </button>
          </div>

          <div class="mb-4">
            <div class="d-flex justify-content-between mb-2">
              <!-- svelte-ignore a11y_label_has_associated_control -->
              <label class="fw-bold small text-uppercase opacity-75">PSI Units</label>
              <button id="copy-psi" class="copy-btn" on:click={() => copyToClipboard(psi, 'psi')} disabled={!psi}>Copy</button>
            </div>
            <input type="number" class="custom-input" placeholder="0.00" bind:value={psi} on:input={updateFromPsi} />
          </div>

          <div class="text-center my-2 opacity-25 fw-bold">⇅</div>

          <div class="mb-4">
            <div class="d-flex justify-content-between mb-2">
              <!-- svelte-ignore a11y_label_has_associated_control -->
              <label class="fw-bold small text-uppercase opacity-75">Bar Units</label>
              <button id="copy-bar" class="copy-btn" on:click={() => copyToClipboard(bar, 'bar')} disabled={!bar}>Copy</button>
            </div>
            <input type="number" class="custom-input" placeholder="0.00" bind:value={bar} on:input={updateFromBar} />
          </div>

          <div class="info-bubble">
            {#if highPrecision}
              <span in:fade>Maximum Precision Enabled (Up to 17 decimals)</span>
            {:else}
              <span in:fade>Standard Mode: 2 Decimal Places</span>
            {/if}
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- About Section -->
<section id="about" class="py-5 bg-white">
  <div class="container py-5">
    <div class="row justify-content-center">
      <div class="col-lg-10">
        <h2 class="fw-bold mb-4 text-center">About the PSI to Bar Converter</h2>
        <p class="lead text-center text-muted mb-5">
          A fast, accurate, and completely private live converter designed for engineers, mechanics, divers, HVAC technicians, and everyday users who need reliable pressure unit conversion.
        </p>
        
        <div class="row g-5">
          <div class="col-md-6">
            <h4 class="fw-semibold mb-3">Why This Tool Exists</h4>
            <p>Pressure measurements are often given in PSI in North America and Bar in most other parts of the world. Switching between these units manually leads to rounding errors, wasted time, and potential safety risks. Our converter solves this by providing <strong>instant bidirectional live conversion</strong> with exceptional mathematical precision.</p>
            <p>We use the exact conversion factor <strong>1 PSI = 0.0689475729317832 Bar</strong> and its precise inverse, ensuring consistency even after multiple conversions. The tool offers two precision modes: clean 2-decimal rounding for daily use and full high-precision (17 decimals for Bar, 13 for PSI) for technical and calibration work.</p>
          </div>
          <div class="col-md-6">
            <h4 class="fw-semibold mb-3">Key Features</h4>
            <ul class="list-unstyled">
              <li class="mb-3"><strong>Live Bidirectional Updates</strong> – Type in either field and see the result instantly.</li>
              <li class="mb-3"><strong>Dual Precision Modes</strong> – Switch between simple 2-decimal view and full 17/13 decimal precision with one click.</li>
              <li class="mb-3"><strong>Copy Buttons</strong> – Quickly copy results to clipboard.</li>
              <li class="mb-3"><strong>100% Client-Side & Private</strong> – Nothing is sent to any server. Your data stays on your device.</li>
              <li class="mb-3"><strong>Mobile-Friendly</strong> – Works perfectly on phones, tablets, and desktops.</li>
            </ul>
          </div>
        </div>
        
        <p class="text-center mt-5 text-muted">
          Built for real-world use by automotive professionals, scuba divers, hydraulic engineers, and anyone who works with pressure systems.
        </p>
      </div>
    </div>
  </div>
</section>

<!-- How To Use Section -->
<section id="how-to-use" class="py-5" style="background: var(--brand-light)">
  <div class="container py-5">
    <div class="row justify-content-center">
      <div class="col-lg-9 text-center">
        <h2 class="fw-bold mb-5">How To Use the PSI to Bar Converter</h2>
        
        <div class="row g-5 text-start">
          <div class="col-md-6">
            <h5 class="fw-semibold mb-3">1. Enter Your Value</h5>
            <p>Type any number into the <strong>PSI</strong> field or the <strong>Bar</strong> field. You can start typing immediately — no need to click or submit anything.</p>
            
            <h5 class="fw-semibold mb-3 mt-5">2. Watch Live Conversion</h5>
            <p>As you type, the opposite field updates instantly with the accurate conversion. The tool maintains perfect synchronization in both directions to prevent rounding drift.</p>
          </div>
          
          <div class="col-md-6">
            <h5 class="fw-semibold mb-3">3. Choose Your Precision</h5>
            <p>Use the toggle button at the top to switch between:</p>
            <p><strong>Simple Mode (2 decimals)</strong> – Perfect for everyday tire checks, compressor settings, and quick reference.</p>
            <p><strong>Full Precision Mode</strong> – Displays 17 decimals for Bar and 13 decimals for PSI. Ideal for engineers, calibration, and technical verification.</p>
            
            <h5 class="fw-semibold mb-3 mt-5">4. Copy Results</h5>
            <p>Click the copy button next to each field to instantly copy the current value to your clipboard for use in notes, reports, or other tools.</p>
          </div>
        </div>
        
        <div class="mt-5">
          <p class="text-muted">The converter works completely offline once the page is loaded and requires no account or installation.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FAQ Section -->
<section id="faq" class="py-5 bg-white">
  <div class="container py-5">
    <h2 class="fw-bold mb-5 text-center">Frequently Asked Questions</h2>
    
    <div class="row justify-content-center">
      <div class="col-lg-9">
        
        <div class="mb-5">
          <h5 class="fw-semibold">Is this converter accurate?</h5>
          <p>Yes. We use extremely high-precision constants (0.0689475729317832 for PSI to Bar and 14.503773773022 for Bar to PSI) for all calculations. The default view shows clean 2-decimal results for practical use, while full precision mode reveals 17 decimals for Bar and 13 decimals for PSI, preventing any visible rounding drift.</p>
        </div>
        
        <div class="mb-5">
          <h5 class="fw-semibold">Why does it show so many decimal places in high precision mode?</h5>
          <p>High precision mode is designed for engineers, calibration technicians, and professionals who need to verify calculations or avoid cumulative errors during repeated conversions. The extra decimals ensure mathematical consistency when switching back and forth between units.</p>
        </div>
        
        <div class="mb-5">
          <h5 class="fw-semibold">Is my data private?</h5>
          <p>Completely. The tool is 100% client-side and stateless. No values you enter are sent to any server, stored, or tracked. Your inputs never leave your browser.</p>
        </div>
        
        <div class="mb-5">
          <h5 class="fw-semibold">Can I use it for professional or industrial work?</h5>
          <p>Yes. The converter is suitable for automotive workshops, hydraulic systems, HVAC servicing, scuba diving, and other technical applications. Always cross-check critical pressures with a calibrated physical gauge.</p>
        </div>
        
        <div class="mb-5">
          <h5 class="fw-semibold">Does it work offline?</h5>
          <p>Yes. Once the page loads, the converter works fully offline with no internet connection required.</p>
        </div>
        
        <div class="mb-5">
          <h5 class="fw-semibold">How do I switch between simple and high precision?</h5>
          <p>Use the precision toggle button located above the input fields. The conversion updates instantly when you change modes.</p>
        </div>
        
      </div>
    </div>
  </div>
</section>

<style>
  .custom-input {
    width: 100%;
    border: 2px solid #eee;
    border-radius: 16px;
    padding: 15px 20px;
    font-size: 1.5rem;
    font-weight: 600;
    text-align: center;
    transition: all 0.3s ease;
    outline: none;
    color: var(--brand-primary);
  }

  .custom-input:focus {
    border-color: var(--brand-primary);
    box-shadow: 0 0 0 4px rgba(146, 43, 62, 0.1);
  }

  .precision-btn {
    background: #f0f0f0;
    border: none;
    padding: 6px 16px;
    border-radius: 50px;
    font-size: 0.8rem;
    font-weight: 700;
    transition: all 0.3s;
  }

  .precision-btn.active {
    background: var(--brand-primary);
    color: white;
  }

  .copy-btn {
    background: transparent;
    border: none;
    color: var(--brand-primary);
    font-weight: 700;
    font-size: 0.75rem;
    text-transform: uppercase;
    letter-spacing: 1px;
    opacity: 0.6;
  }

  .copy-btn:hover:not(:disabled) { opacity: 1; }

  .info-bubble {
    background: var(--brand-light);
    color: var(--brand-primary);
    padding: 12px;
    border-radius: 12px;
    text-align: center;
    font-size: 0.85rem;
    font-weight: 600;
  }
</style>
<script lang="ts">
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Why Accurate PSI to Bar Conversion Matters for Tire Safety', 
      description: 'Discover how even small conversion errors can affect vehicle handling, fuel efficiency, and safety. Learn practical tips for everyday tire pressure checks.',
      category: 'Safety' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'Understanding the Technical Difference Between PSI and Bar', 
      description: 'A clear explanation of the two pressure units, their origins, and when each is commonly used in automotive, industrial, and diving applications.',
      category: 'Education'
    },
    { 
      href: '/blog/posts/post3', 
      title: 'How Live Bidirectional Conversion Improves Accuracy', 
      description: 'Explore how real-time updates in both directions help eliminate rounding errors and provide consistent results when switching between PSI and Bar.',
      category: 'Tech'
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Precision Levels Explained: 2 Decimals vs Full High Precision', 
      description: 'When to use simple 2-decimal rounding for quick checks and when full 17/13 decimal precision is beneficial for engineering and calibration work.',
      category: 'Engineering'
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Common Applications: From Car Tires to Hydraulic Systems', 
      description: 'Real-world scenarios where PSI to Bar conversion is essential, including automotive, scuba diving, HVAC, and pneumatic tools.',
      category: 'Guides'
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Avoiding Conversion Drift in Repeated Calculations', 
      description: 'Learn why using consistent high-precision constants prevents small errors from accumulating when performing multiple conversions.',
      category: 'Math'
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Best Practices for Using Pressure Converters in the Field', 
      description: 'Tips for mechanics, engineers, and enthusiasts to get the most reliable results from a live PSI–Bar converter on mobile or desktop.',
      category: 'Tips'
    }
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Insights</title>
  <meta name="description" content="In-depth articles about pressure unit conversion, precision, and best practices." />
</svelte:head>

<div class="blog-wrapper">
  <div class="container py-5">
    <header class="blog-header text-center" in:fade={{ duration: 800 }}>
      <span class="badge-accent mb-3">AxelBase Knowledge Hub</span>
      <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-primary)">
        Pressure Insights
      </h1>
      <p class="subtitle lead text-muted mx-auto" style="max-width: 650px;">
        Technical guides and practical advice for accurate conversion between PSI and Bar.
      </p>
    </header>

    <div class="posts-grid">
      {#each posts as post, i}
        <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
          <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
            <div class="card-body d-flex flex-column p-4">
              <div class="d-flex justify-content-between align-items-center mb-3">
                <span class="post-category">{post.category}</span>
                <span class="dot"></span>
              </div>
              <h2 class="post-title">{post.title}</h2>
              <p class="post-description flex-grow-1">{post.description}</p>
              <div class="read-more-group">
                <span class="read-more">Read Article</span>
                <span class="arrow">→</span>
              </div>
            </div>
          </a>
        </div>
      {/each}
    </div>
  </div>
</div>

<style>
  .blog-wrapper {
    background: linear-gradient(180deg, #fdf2f4 0%, #fafafa 300px);
    min-height: 100vh;
  }

  .blog-header {
    margin-bottom: 5rem;
    padding-top: 2rem;
  }

  .badge-accent {
    display: inline-block;
    background: rgba(146, 43, 62, 0.1);
    color: var(--brand-primary);
    padding: 6px 16px;
    border-radius: 50px;
    font-weight: 700;
    font-size: 0.75rem;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 2rem;
  }

  /* Bubbly Glassmorphism Card */
  .post-card {
    border: 1px solid rgba(146, 43, 62, 0.05);
    border-radius: 28px;
    background: white;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.03);
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    overflow: hidden;
  }

  .post-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 20px 40px rgba(146, 43, 62, 0.1);
    border-color: rgba(146, 43, 62, 0.2);
  }

  .post-category {
    font-size: 0.7rem;
    font-weight: 800;
    color: var(--brand-primary);
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .dot {
    height: 6px;
    width: 6px;
    background-color: var(--brand-primary);
    border-radius: 50%;
    opacity: 0.3;
  }

  .post-title {
    font-size: 1.4rem;
    font-weight: 700;
    color: #1a1a1a;
    margin-bottom: 1rem;
    line-height: 1.3;
    transition: color 0.3s;
  }

  .post-card:hover .post-title {
    color: var(--brand-primary);
  }

  .post-description {
    color: #666;
    font-size: 0.95rem;
    line-height: 1.6;
    margin-bottom: 1.5rem;
  }

  .read-more-group {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-top: auto;
  }

  .read-more {
    font-weight: 700;
    color: var(--brand-primary);
    font-size: 0.9rem;
  }

  .arrow {
    color: var(--brand-primary);
    transition: transform 0.3s ease;
  }

  .post-card:hover .arrow {
    transform: translateX(5px);
  }

  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>
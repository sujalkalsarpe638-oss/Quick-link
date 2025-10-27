<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>QuickLink - Lightning Fast URL Shortener</title>
    <style>
        /* Design System Variables */
        :root {
            --color-primary: #667eea;
            --color-secondary: #764ba2;
            --color-accent: #4facfe;
            --color-success: #21808d;
            --color-background: #f5f7fa;
            --color-surface: #ffffff;
            --color-text: #2d3748;
            --color-text-secondary: #718096;
            --color-border: #e2e8f0;
            --color-error: #e53e3e;
            --shadow-sm: 0 2px 4px rgba(0,0,0,0.05);
            --shadow-md: 0 4px 12px rgba(0,0,0,0.1);
            --shadow-lg: 0 10px 30px rgba(0,0,0,0.15);
            --radius-sm: 6px;
            --radius-md: 12px;
            --radius-lg: 16px;
            --space-xs: 8px;
            --space-sm: 12px;
            --space-md: 16px;
            --space-lg: 24px;
            --space-xl: 32px;
            --space-2xl: 48px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: var(--color-text);
            line-height: 1.6;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Header */
        header {
            background: rgba(255, 255, 255, 0.98);
            backdrop-filter: blur(10px);
            box-shadow: var(--shadow-sm);
            padding: var(--space-lg) 0;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 var(--space-lg);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: var(--space-sm);
        }

        .logo-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, var(--color-primary), var(--color-accent));
            border-radius: var(--radius-md);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            color: white;
            font-size: 20px;
        }

        .logo-text h1 {
            font-size: 24px;
            background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .tagline {
            font-size: 12px;
            color: var(--color-text-secondary);
            font-weight: 500;
        }

        /* Top Ad Banner */
        .top-ad-banner {
            max-width: 1200px;
            margin: var(--space-lg) auto;
            padding: 0 var(--space-lg);
            display: flex;
            justify-content: center;
        }

        .ad-slot {
            background: rgba(255, 255, 255, 0.95);
            border: 2px dashed var(--color-border);
            border-radius: var(--radius-md);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--color-text-secondary);
            font-size: 14px;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .ad-slot:hover {
            border-color: var(--color-primary);
            background: white;
        }

        .ad-leaderboard {
            width: 728px;
            height: 90px;
        }

        .ad-rectangle {
            width: 300px;
            height: 250px;
        }

        .ad-mobile {
            width: 320px;
            height: 50px;
            display: none;
        }

        /* Main Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: var(--space-2xl) var(--space-lg);
        }

        .main-layout {
            display: grid;
            grid-template-columns: 1fr 320px;
            gap: var(--space-xl);
        }

        /* Hero Section */
        .hero {
            background: white;
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-lg);
            padding: var(--space-2xl);
            margin-bottom: var(--space-xl);
            animation: slideUp 0.6s ease-out;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero-title {
            font-size: 36px;
            font-weight: 700;
            margin-bottom: var(--space-sm);
            background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-subtitle {
            font-size: 18px;
            color: var(--color-text-secondary);
            margin-bottom: var(--space-xl);
        }

        /* Form Styles */
        .shortener-form {
            display: flex;
            flex-direction: column;
            gap: var(--space-md);
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: var(--space-xs);
        }

        label {
            font-weight: 600;
            color: var(--color-text);
            font-size: 14px;
        }

        input[type="text"],
        input[type="url"] {
            padding: var(--space-md);
            border: 2px solid var(--color-border);
            border-radius: var(--radius-md);
            font-size: 16px;
            transition: all 0.3s ease;
            background: var(--color-surface);
        }

        input:focus {
            outline: none;
            border-color: var(--color-primary);
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        input::placeholder {
            color: var(--color-text-secondary);
        }

        .form-hint {
            font-size: 12px;
            color: var(--color-text-secondary);
        }

        .btn {
            padding: var(--space-md) var(--space-xl);
            border: none;
            border-radius: var(--radius-md);
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: var(--space-xs);
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));
            color: white;
            box-shadow: var(--shadow-md);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-lg);
        }

        .btn-primary:active {
            transform: translateY(0);
        }

        .btn-copy {
            background: var(--color-success);
            color: white;
            padding: var(--space-sm) var(--space-lg);
            font-size: 14px;
        }

        .btn-copy:hover {
            background: #1a6570;
        }

        .btn-copy.copied {
            background: #2ecc71;
        }

        /* Result Section */
        .result-section {
            background: linear-gradient(135deg, rgba(102, 126, 234, 0.1), rgba(79, 172, 254, 0.1));
            border: 2px solid var(--color-primary);
            border-radius: var(--radius-lg);
            padding: var(--space-xl);
            margin-top: var(--space-xl);
            display: none;
            animation: slideUp 0.4s ease-out;
        }

        .result-section.show {
            display: block;
        }

        .result-label {
            font-size: 14px;
            font-weight: 600;
            color: var(--color-text-secondary);
            margin-bottom: var(--space-xs);
        }

        .result-url {
            display: flex;
            align-items: center;
            gap: var(--space-md);
            background: white;
            padding: var(--space-md);
            border-radius: var(--radius-md);
            margin-bottom: var(--space-md);
        }

        .short-url {
            flex: 1;
            font-size: 20px;
            font-weight: 600;
            color: var(--color-primary);
            text-decoration: none;
        }

        .short-url:hover {
            text-decoration: underline;
        }

        .original-url {
            font-size: 12px;
            color: var(--color-text-secondary);
            word-break: break-all;
        }

        /* Link History */
        .history-section {
            background: white;
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-md);
            padding: var(--space-xl);
        }

        .section-title {
            font-size: 24px;
            font-weight: 700;
            margin-bottom: var(--space-lg);
            color: var(--color-text);
        }

        .history-list {
            display: flex;
            flex-direction: column;
            gap: var(--space-md);
        }

        .history-item {
            background: var(--color-background);
            border: 1px solid var(--color-border);
            border-radius: var(--radius-md);
            padding: var(--space-md);
            transition: all 0.3s ease;
        }

        .history-item:hover {
            border-color: var(--color-primary);
            box-shadow: var(--shadow-sm);
            transform: translateX(4px);
        }

        .history-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: var(--space-xs);
        }

        .history-short-url {
            font-weight: 600;
            color: var(--color-primary);
            font-size: 16px;
            text-decoration: none;
        }

        .history-clicks {
            display: flex;
            align-items: center;
            gap: 4px;
            font-size: 14px;
            color: var(--color-text-secondary);
            background: white;
            padding: 4px 12px;
            border-radius: var(--radius-sm);
        }

        .history-original {
            font-size: 13px;
            color: var(--color-text-secondary);
            word-break: break-all;
        }

        .empty-state {
            text-align: center;
            padding: var(--space-xl);
            color: var(--color-text-secondary);
        }

        .empty-icon {
            font-size: 48px;
            margin-bottom: var(--space-md);
            opacity: 0.5;
        }

        /* Sidebar */
        .sidebar {
            display: flex;
            flex-direction: column;
            gap: var(--space-lg);
        }

        .affiliate-banner {
            background: rgba(255, 255, 255, 0.98);
            border: 2px dashed var(--color-border);
            border-radius: var(--radius-md);
            padding: var(--space-lg);
            text-align: center;
            color: var(--color-text-secondary);
            font-size: 14px;
            font-weight: 500;
            min-height: 250px;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
        }

        .affiliate-banner:hover {
            border-color: var(--color-accent);
            background: white;
        }

        /* Toast Notification */
        .toast {
            position: fixed;
            bottom: var(--space-xl);
            right: var(--space-xl);
            background: var(--color-success);
            color: white;
            padding: var(--space-md) var(--space-lg);
            border-radius: var(--radius-md);
            box-shadow: var(--shadow-lg);
            display: none;
            align-items: center;
            gap: var(--space-sm);
            z-index: 1000;
            animation: slideIn 0.3s ease-out;
        }

        .toast.show {
            display: flex;
        }

        @keyframes slideIn {
            from {
                transform: translateX(400px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        /* Footer Ad */
        .footer-ad {
            max-width: 1200px;
            margin: var(--space-2xl) auto;
            padding: 0 var(--space-lg);
            display: flex;
            justify-content: center;
        }

        .bottom-affiliate {
            max-width: 1200px;
            margin: var(--space-xl) auto var(--space-2xl);
            padding: 0 var(--space-lg);
            display: flex;
            justify-content: center;
        }

        /* Footer */
        footer {
            background: rgba(255, 255, 255, 0.98);
            padding: var(--space-xl) 0;
            text-align: center;
            color: var(--color-text-secondary);
            font-size: 14px;
        }

        /* Responsive Design */
        @media (max-width: 1024px) {
            .main-layout {
                grid-template-columns: 1fr;
            }

            .sidebar {
                order: -1;
            }

            .ad-leaderboard {
                width: 100%;
                max-width: 728px;
            }
        }

        @media (max-width: 768px) {
            .hero-title {
                font-size: 28px;
            }

            .hero-subtitle {
                font-size: 16px;
            }

            .hero {
                padding: var(--space-lg);
            }

            .container {
                padding: var(--space-lg) var(--space-md);
            }

            .ad-leaderboard {
                display: none;
            }

            .ad-mobile {
                display: flex;
                width: 100%;
                max-width: 320px;
            }

            .result-url {
                flex-direction: column;
                align-items: flex-start;
            }

            .short-url {
                font-size: 16px;
            }

            .toast {
                bottom: var(--space-md);
                right: var(--space-md);
                left: var(--space-md);
            }
        }

        @media (max-width: 480px) {
            .header-content {
                flex-direction: column;
                gap: var(--space-sm);
            }

            .logo-text h1 {
                font-size: 20px;
            }

            .hero-title {
                font-size: 24px;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="header-content">
            <div class="logo">
                <div class="logo-icon">⚡</div>
                <div class="logo-text">
                    <h1>QuickLink</h1>
                    <div class="tagline">Lightning Fast URL Shortener</div>
                </div>
            </div>
        </div>
    </header>

    <!-- Top Ad Banner -->
    <div class="top-ad-banner">
        <div class="ad-slot ad-leaderboard">
            📢 Ad Space - Google AdSense Leaderboard (728x90)
        </div>
        <div class="ad-slot ad-mobile">
            📢 Mobile Ad (320x50)
        </div>
    </div>

    <!-- Main Content -->
    <div class="container">
        <div class="main-layout">
            <!-- Main Content Area -->
            <div class="main-content">
                <!-- Hero Section with Form -->
                <section class="hero">
                    <h2 class="hero-title">Shorten Your Links Instantly</h2>
                    <p class="hero-subtitle">Transform long URLs into short, shareable links in seconds. Track clicks and manage your links with ease.</p>
                    
                    <form class="shortener-form" id="shortenerForm">
                        <div class="form-group">
                            <label for="longUrl">Enter your long URL</label>
                            <input 
                                type="url" 
                                id="longUrl" 
                                placeholder="https://www.example.com/very/long/url/path/to/page"
                                required
                            >
                        </div>
                        
                        <div class="form-group">
                            <label for="customSlug">Custom short code (optional)</label>
                            <input 
                                type="text" 
                                id="customSlug" 
                                placeholder="my-custom-link"
                                maxlength="20"
                                pattern="[a-zA-Z0-9-_]+"
                            >
                            <span class="form-hint">Leave empty for auto-generated code. Use only letters, numbers, hyphens, and underscores.</span>
                        </div>
                        
                        <button type="submit" class="btn btn-primary">
                            ⚡ Shorten URL
                        </button>
                    </form>

                    <!-- Result Section -->
                    <div class="result-section" id="resultSection">
                        <div class="result-label">Your shortened link is ready! 🎉</div>
                        <div class="result-url">
                            <a href="#" class="short-url" id="shortUrlLink" target="_blank"></a>
                            <button class="btn btn-copy" id="copyBtn">
                                📋 Copy
                            </button>
                        </div>
                        <div class="original-url">
                            Original: <span id="originalUrlText"></span>
                        </div>
                    </div>
                </section>

                <!-- Link History -->
                <section class="history-section">
                    <h3 class="section-title">Recent Links</h3>
                    <div class="history-list" id="historyList">
                        <div class="empty-state">
                            <div class="empty-icon">🔗</div>
                            <div>No links yet. Start by shortening your first URL above!</div>
                        </div>
                    </div>
                </section>
            </div>

            <!-- Sidebar with Ads -->
            <aside class="sidebar">
                <div class="ad-slot ad-rectangle">
                    📢 Ad Space<br>Google AdSense<br>(300x250)
                </div>
                <div class="affiliate-banner">
                    🤝 Affiliate Partner<br>Banner Space<br>(300x250)
                </div>
                <div class="affiliate-banner">
                    🤝 Affiliate Partner<br>Banner Space<br>(300x250)
                </div>
            </aside>
        </div>
    </div>

    <!-- Bottom Affiliate Banner -->
    <div class="bottom-affiliate">
        <div class="affiliate-banner" style="width: 100%; max-width: 728px;">
            🤝 Affiliate Partner Banner - Full Width (728x250)
        </div>
    </div>

    <!-- Footer Ad Banner -->
    <div class="footer-ad">
        <div class="ad-slot ad-leaderboard">
            📢 Ad Space - Google AdSense Leaderboard (728x90)
        </div>
        <div class="ad-slot ad-mobile">
            📢 Mobile Ad (320x50)
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <p>&copy; 2025 QuickLink. All rights reserved. | Built with ❤️ for fast link sharing</p>
    </footer>

    <!-- Toast Notification -->
    <div class="toast" id="toast">
        <span id="toastMessage">Link copied to clipboard!</span>
    </div>

    <script>
        // In-memory data storage
        let linksData = [
            {
                shortCode: 'abc123',
                shortUrl: 'short.ly/abc123',
                originalUrl: 'https://www.example.com/very/long/url/path/to/page',
                clicks: 245
            },
            {
                shortCode: 'xyz789',
                shortUrl: 'short.ly/xyz789',
                originalUrl: 'https://www.another-example.com/another/long/path',
                clicks: 128
            }
        ];

        // DOM Elements
        const form = document.getElementById('shortenerForm');
        const longUrlInput = document.getElementById('longUrl');
        const customSlugInput = document.getElementById('customSlug');
        const resultSection = document.getElementById('resultSection');
        const shortUrlLink = document.getElementById('shortUrlLink');
        const originalUrlText = document.getElementById('originalUrlText');
        const copyBtn = document.getElementById('copyBtn');
        const historyList = document.getElementById('historyList');
        const toast = document.getElementById('toast');
        const toastMessage = document.getElementById('toastMessage');

        // Generate random short code
        function generateShortCode() {
            const chars = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
            let code = '';
            for (let i = 0; i < 6; i++) {
                code += chars.charAt(Math.floor(Math.random() * chars.length));
            }
            return code;
        }

        // Validate URL
        function isValidUrl(string) {
            try {
                new URL(string);
                return true;
            } catch (_) {
                return false;
            }
        }

        // Show toast notification
        function showToast(message, duration = 3000) {
            toastMessage.textContent = message;
            toast.classList.add('show');
            setTimeout(() => {
                toast.classList.remove('show');
            }, duration);
        }

        // Render history
        function renderHistory() {
            if (linksData.length === 0) {
                historyList.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-icon">🔗</div>
                        <div>No links yet. Start by shortening your first URL above!</div>
                    </div>
                `;
                return;
            }

            historyList.innerHTML = linksData.map(link => `
                <div class="history-item">
                    <div class="history-header">
                        <a href="#" class="history-short-url" onclick="incrementClicks('${link.shortCode}'); return false;">
                            ${link.shortUrl}
                        </a>
                        <div class="history-clicks">
                            👁️ ${link.clicks} clicks
                        </div>
                    </div>
                    <div class="history-original">${link.originalUrl}</div>
                </div>
            `).join('');
        }

        // Increment clicks
        function incrementClicks(shortCode) {
            const link = linksData.find(l => l.shortCode === shortCode);
            if (link) {
                link.clicks++;
                renderHistory();
                showToast('Click recorded! 📊');
            }
        }

        // Handle form submission
        form.addEventListener('submit', (e) => {
            e.preventDefault();
            
            const longUrl = longUrlInput.value.trim();
            const customSlug = customSlugInput.value.trim();

            // Validate URL
            if (!isValidUrl(longUrl)) {
                showToast('❌ Please enter a valid URL', 3000);
                return;
            }

            // Check if custom slug already exists
            if (customSlug && linksData.some(l => l.shortCode === customSlug)) {
                showToast('❌ This custom code is already in use. Try another one!', 3000);
                return;
            }

            // Generate or use custom short code
            const shortCode = customSlug || generateShortCode();
            const shortUrl = `short.ly/${shortCode}`;

            // Create new link object
            const newLink = {
                shortCode,
                shortUrl,
                originalUrl: longUrl,
                clicks: 0
            };

            // Add to beginning of array
            linksData.unshift(newLink);

            // Update result section
            shortUrlLink.textContent = shortUrl;
            shortUrlLink.href = longUrl;
            originalUrlText.textContent = longUrl;
            resultSection.classList.add('show');

            // Render updated history
            renderHistory();

            // Show success toast
            showToast('✨ Link shortened successfully!');

            // Reset form
            form.reset();

            // Scroll to result
            resultSection.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        });

        // Copy to clipboard
        copyBtn.addEventListener('click', async () => {
            const shortUrl = shortUrlLink.textContent;
            
            try {
                await navigator.clipboard.writeText(shortUrl);
                copyBtn.textContent = '✅ Copied!';
                copyBtn.classList.add('copied');
                showToast('📋 Link copied to clipboard!');
                
                setTimeout(() => {
                    copyBtn.textContent = '📋 Copy';
                    copyBtn.classList.remove('copied');
                }, 2000);
            } catch (err) {
                // Fallback for older browsers
                const textArea = document.createElement('textarea');
                textArea.value = shortUrl;
                textArea.style.position = 'fixed';
                textArea.style.left = '-999999px';
                document.body.appendChild(textArea);
                textArea.select();
                try {
                    document.execCommand('copy');
                    showToast('📋 Link copied to clipboard!');
                } catch (e) {
                    showToast('❌ Failed to copy. Please copy manually.', 3000);
                }
                document.body.removeChild(textArea);
            }
        });

        // Initialize history on page load
        renderHistory();
    </script>
    <!-- Begin Perplexity AI Blog Promotion Section -->
<section id="blogs" style="background: #f5f7fa; padding: 48px 0; margin-top: 48px;">
  <div style="max-width: 900px; margin: 0 auto; padding: 0 24px;">
    <h2 style="font-size: 2em; color: #764ba2; margin-bottom: 24px; text-align: center; font-weight: 700;">
      Discover Perplexity AI – The Future of Smart Assistance!
    </h2>
    
    <!-- Blog Post 1 -->
    <article style="background: #fff; border-radius: 12px; box-shadow: 0 4px 12px rgba(76, 175, 254, 0.06); margin-bottom: 32px; padding: 32px;">
      <h3 style="color: #667eea;">Unlock Productivity Like Never Before with Perplexity AI</h3>
      <p>
        Tired of searching endlessly for information? <strong>Perplexity AI</strong> is your new go-to knowledge assistant that helps you get instant, accurate answers to all your queries. Whether you’re working, studying, or just curious, you’ll love the ease and intelligence Perplexity AI brings to your daily digital life.
      </p>
      <ul style="margin: 24px 0 24px 16px;">
        <li>Ask any question and get answers from trusted sources, <a href="https://pplx.ai/sujalkalsa24069" style="color: #4facfe; text-decoration: underline;" target="_blank">right here</a>.</li>
        <li>Summarize articles or create research outlines in seconds—try it with my <a href="https://pplx.ai/sujalkalsa24069" style="color: #764ba2;" target="_blank">Perplexity AI referral link</a>.</li>
        <li>Getting started is FREE—just <a href="https://pplx.ai/sujalkalsa24069" style="color: #21808d; font-weight: bold;" target="_blank">sign up now</a>!</li>
      </ul>
      <p>
        I recommend you check out Perplexity AI today: <a href="https://pplx.ai/sujalkalsa24069" style="background: linear-gradient(90deg,#667eea,#4facfe); color: #fff; padding: 6px 16px; border-radius: 8px; margin-left: 6px; text-decoration: none; font-weight: 500;" target="_blank">Explore Perplexity AI →</a>
      </p>
    </article>

    <!-- Blog Post 2 -->
    <article style="background: #fff; border-radius: 12px; box-shadow: 0 4px 12px rgba(103, 126, 234, 0.06); margin-bottom: 32px; padding: 32px;">
      <h3 style="color: #764ba2;">How Perplexity AI Makes Research and Content Creation Effortless</h3>
      <p>
        Staying ahead in today’s world means having quick access to reliable, AI-powered tools. <a href="https://pplx.ai/sujalkalsa24069" style="color: #764ba2;" target="_blank"><strong>Perplexity AI</strong></a> is the answer for students, professionals, and creators. Its ability to synthesize information, provide concise answers, and generate content ideas is truly next-level.
      </p>
      <ul style="margin: 24px 0 24px 16px;">
        <li>Need help outlining a document? Use <a href="https://pplx.ai/sujalkalsa24069" style="color: #4facfe;" target="_blank">Perplexity AI here</a>.</li>
        <li>Looking to summarize long research articles? Try <a href="https://pplx.ai/sujalkalsa24069" style="color: #21808d; font-weight: bold;" target="_blank">Perplexity AI now</a> for free.</li>
        <li>Collaborate with intelligent, context-aware assistance—experience the magic on <a href="https://pplx.ai/sujalkalsa24069" target="_blank" style="text-decoration: underline;">Perplexity AI</a>.</li>
      </ul>
      <p>
        Make your work and study life easier—get started with my referral:<br/>
        <a href="https://pplx.ai/sujalkalsa24069" style="display: inline-block; margin-top: 12px; background: linear-gradient(90deg,#4facfe,#667eea); color: #fff; padding: 10px 22px; border-radius: 8px; text-decoration: none; font-weight: 600;" target="_blank">Start with Perplexity AI →</a>
      </p>
    </article>

    <!-- Blog Post 3 -->
    <article style="background: #fff; border-radius: 12px; box-shadow: 0 4px 12px rgba(118, 75, 162, 0.06); margin-bottom: 32px; padding: 32px;">
      <h3 style="color: #21808d;">Why I Recommend Perplexity AI for Everyone</h3>
      <p>
        After testing countless AI tools, I keep coming back to <a href="https://pplx.ai/sujalkalsa24069" style="color: #21808d; font-weight: bold;" target="_blank">Perplexity AI</a> for its clean interface, accurate answers, and powerful features. It really feels like having a supercharged search engine and a personal assistant in one!
      </p>
      <ul style="margin: 24px 0 24px 16px;">
        <li>Get instant answers to tough questions <a href="https://pplx.ai/sujalkalsa24069" style="color: #764ba2;" target="_blank">with Perplexity AI</a>.</li>
        <li>Enhance your productivity by leveraging the advanced AI chat—start here: <a href="https://pplx.ai/sujalkalsa24069" style="color: #4facfe;" target="_blank">Referral Signup</a>.</li>
        <li>Perfect for professionals, creators, or anyone seeking knowledge—try it at <a href="https://pplx.ai/sujalkalsa24069" style="color: #667eea;" target="_blank">Perplexity AI</a>.</li>
      </ul>
      <p>
        Ready for a better digital workspace? <a href="https://pplx.ai/sujalkalsa24069" style="background: linear-gradient(90deg,#21808d,#764ba2); color: #fff; padding: 8px 20px; border-radius: 8px; margin-left: 6px; text-decoration: none; font-weight: 500;" target="_blank">Try Perplexity AI for Free</a>
      </p>
    </article>
  </div>
</section>
<!-- End Perplexity AI Blog Promotion Section -->

</body>
</html>

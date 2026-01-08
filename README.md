    
# 📚 BookStack Stale Page Alert (Local Hosting Edition)

> **A "gamified" customization to keep wiki content fresh, using a locally hosted animation library.**

This version hosts the confetti engine directly on your BookStack server, ensuring the animation works even if your instance is on an intranet without internet access.

---

The image below is a reference to what you specify the number of days is considered outdated.
To give an example I set it to 0.
But it could be anything you want like 180 days for example.

<img width="1876" height="975" alt="image" src="https://github.com/user-attachments/assets/c3ae1d8a-10e6-47d2-8f67-66bb245034cc" />
<img width="1924" height="1204" alt="image" src="https://github.com/user-attachments/assets/d45b9bee-c9a5-4d63-833c-ed07acb6e80d" />


## 📂 Step 1: Server Setup

Before adding the code to BookStack, you must download the library and set the permissions on your server.

**1. Navigate to your BookStack public directory**
*(Adjust the path below if your installation is in a different location, e.g., `/var/www/bookstack/public`)*
```bash
cd /var/www/bookstack/public
```
  
2. Create the custom folder
``` Bash
mkdir custom-js
```
  
3. Download the library and save it as confetti.js
``` Bash    
wget -O custom-js/confetti.js https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js
```

4. Set Permissions
Ensure the web server (usually www-data) can read and execute the file.
``` Bash
chown -R www-data:www-data custom-js
chmod -R 755 custom-js
```

🚀 Step 2: Installation

Log in to your BookStack instance as an Admin.
Navigate to Settings > Customization.
Scroll down to Custom HTML Head Content.
Paste the code block below.

If you want to use the online version of the confetti you need to remove this line.
```
<script src="/custom-js/confetti.js"></script>
```
If you want to use the local offline version remove this line.
```
<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
```

💻 The Code

``` Html
<script src="/custom-js/confetti.js"></script>
<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

<style>
    /* --- CSS: Button Styles --- */
    .partner-btn {
        background-color: #206ea7 !important;
        color: white !important;
        text-decoration: none !important;
        font-weight: 600 !important;
        font-size: 12px !important;
        padding: 8px 18px !important;
        border-radius: 4px !important; 
        display: inline-flex !important;
        align-items: center !important;
        border: none !important;
        transition: all 0.2s ease !important;
        cursor: pointer !important;
        white-space: nowrap; 
    }
    .partner-btn:hover {
        background-color: #1a5c8e !important;
        transform: translateY(-1px);
        box-shadow: 0 4px 12px rgba(32, 110, 167, 0.3) !important;
    }

    /* --- CSS: Banner Styles --- */
    .stale-banner {
        display: flex; 
        align-items: center; 
        justify-content: space-between;
        padding: 12px 24px; 
        margin: 20px 0; 
        background-color: #ffffff; 
        border: 1px solid #e5e7eb;
        border-left: 4px solid #206ea7;
        border-radius: 4px; 
        font-size: 14px; 
        color: #374151;
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
        box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
        animation: fadeIn 0.4s ease-out;
    }

    .stale-content-wrapper {
        display: flex; 
        align-items: center; 
        gap: 15px; 
        padding-right: 20px; 
    }

    .stale-icon-box {
        background: #e6f4ff; 
        padding: 6px; 
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
    }

    .stale-actions {
        display: flex; 
        align-items: center;
        flex-shrink: 0; 
    }

    /* --- CSS: Close Button (X) --- */
    .stale-dismiss {
        background: none;
        border: none;
        color: #9ca3af;
        cursor: pointer;
        font-size: 18px;
        line-height: 1;
        transition: color 0.2s;
        
        margin-left: 16px;          
        padding-left: 16px;         
        border-left: 1px solid #e5e7eb; 
        height: 24px;               
        display: flex;
        align-items: center;
    }
    .stale-dismiss:hover {
        color: #ef4444; 
    }

    @keyframes fadeIn {
        from { opacity: 0; transform: translateY(-5px); }
        to { opacity: 1; transform: translateY(0); }
    }
</style>

<script>
(function() {
    // --- CONFIGURATION ---
    const CONFIG = {
        daysThreshold: 0,           
        storageKeyPrefix: 'bs_stale_dismiss_', 
        confettiColors: ['#206ea7', '#47b1f3', '#167db1'],
        
        // UPDATED: Duration in milliseconds (2500ms = 2.5 seconds)
        redirectDelay: 2500          
    };

    function initStaleCheck() {
        if (window.location.href.endsWith('/edit')) return;

        const pageId = window.location.pathname; 
        if (sessionStorage.getItem(CONFIG.storageKeyPrefix + pageId)) {
            return; 
        }

        const metaItems = document.querySelectorAll('.page-meta [title], .entity-meta-item [title]');
        if (metaItems.length === 0) return;

        const meta = metaItems[metaItems.length - 1]; 
        const lastUpdatedDate = new Date(meta.getAttribute('title'));

        if (isNaN(lastUpdatedDate)) return;

        const diffDays = Math.floor(Math.abs(new Date() - lastUpdatedDate) / (1000 * 60 * 60 * 24));

        if (diffDays >= CONFIG.daysThreshold) {
            createBanner(diffDays, pageId);
        }
    }

    function createBanner(days, pageId) {
        const banner = document.createElement('div');
        banner.className = 'stale-banner';
        
        banner.innerHTML = `
            <div class="stale-content-wrapper">
                <div class="stale-icon-box">
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#206ea7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 14.66V20a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5.34"></path><polygon points="18 2 22 6 12 16 8 16 8 12 18 2"></polygon></svg>
                </div>
                <span>
                    This page hasn't been updated in <strong>${days} days</strong>. Is the content still accurate?
                </span>
            </div>
            <div class="stale-actions">
                <a href="${window.location.href}/edit" id="confetti-btn" class="partner-btn">Review Page</a>
                <button id="dismiss-btn" class="stale-dismiss" title="Dismiss for this session">&times;</button>
            </div>
        `;

        const target = document.querySelector('.page-content') || document.querySelector('article');
        if (target) {
            target.prepend(banner);
            attachEventListeners(pageId);
        }
    }

    function attachEventListeners(pageId) {
        document.getElementById('confetti-btn').addEventListener('click', function(e) {
            e.preventDefault();
            
            // This now uses the new 2500ms delay
            const end = Date.now() + CONFIG.redirectDelay;
            
            (function frame() {
                confetti({ particleCount: 3, angle: 60, spread: 55, origin: { x: 0 }, colors: CONFIG.confettiColors });
                confetti({ particleCount: 3, angle: 120, spread: 55, origin: { x: 1 }, colors: CONFIG.confettiColors });
                
                // Keep firing until the time runs out
                if (Date.now() < end) requestAnimationFrame(frame);
            }());

            setTimeout(() => { window.location.href = this.href; }, CONFIG.redirectDelay);
        });

        document.getElementById('dismiss-btn').addEventListener('click', function() {
            sessionStorage.setItem(CONFIG.storageKeyPrefix + pageId, 'true');
            const banner = document.querySelector('.stale-banner');
            banner.style.opacity = '0';
            banner.style.transform = 'translateY(-10px)';
            banner.style.transition = 'all 0.3s ease';
            setTimeout(() => banner.remove(), 300);
        });
    }

    if (document.readyState === "complete") {
        initStaleCheck();
    } else {
        window.addEventListener('load', initStaleCheck);
    }
})();
</script>
```

  

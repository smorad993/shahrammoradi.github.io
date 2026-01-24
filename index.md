---
layout: home
---
<div style="text-align: left; direction: ltr; margin-bottom: 20px;">
    <a href="{{ site.baseurl }}/en/" style="text-decoration: none; font-size: 1.2rem;" title="Switch to English">
        🇺🇸 <span style="font-family: sans-serif; font-size: 0.9rem;">English Version</span>
    </a>
</div>
# 👋 سلام، من شهرام هستم

من یک **مهندس DevOps و اتوماسیون شبکه** ساکن آناپولیس، مریلند هستم. تمرکز من بر ساده‌سازی زیرساخت‌های پیچیده با استفاده از کدنویسی است.

---

### 🚀 تخصص‌های اصلی
* **Infrastructure as Code:** Ansible, Terraform
* **Cloud & Virtualization:** AWS, VMware, Kubernetes
* **Network Vendors:** Nokia (NetAct, MantaRay), Ciena, Cisco
* **Programming:** Python (Automation scripts), Pine Script

---
### ✍️ آخرین یادداشت‌های فنی
<script>
  // بررسی زبان مرورگر کاربر
  var userLang = navigator.language || navigator.userLanguage; 
  
  // اگر زبان انگلیسی بود و کاربر قبلاً دستی به سایت فارسی نیامده بود
  if (userLang.startsWith('en') && !sessionStorage.getItem('langRedirected')) {
    sessionStorage.setItem('langRedirected', 'true');
    window.location.href = "{{ site.baseurl }}/en/";
  }
</script>

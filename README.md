# 🔎 Browser Extension Security Audit – Complete Practical Report

Modern browsers allow extensions to improve productivity, but they also introduce security risks. Some extensions silently track user activity, inject ads, or steal session data.  
In this task, I performed a full browser extension audit to remove unknown/unnecessary plugins and ensure safe browsing.

---

## ✅ Objective  
To examine installed browser extensions, identify suspicious ones, and remove them to improve performance and security.

---

## 🖥️ Environment Used  
| Component | Details |
|---|---|
Browser | Google Chrome |
OS | Linux (for backup command) |
Audit Method | Manual extension review |
Mode Used | Developer Mode |
Result | 1 suspicious extension removed ✅ |

---

## ⚙️ Step 1 — Open Extension Manager

To review browser extensions, I opened Chrome's extension panel:

```

chrome://extensions/

```

Then I enabled **Developer Mode** (top-right corner) to view internal IDs and installation source.

> 📷 *Screenshot: Chrome Extensions page with Developer Mode ON*

---

## 🧾 Step 2 — Review Installed Extensions

I checked every installed extension and asked:

- Do I remember installing it?
- Is the developer trusted?
- Is it still useful or required?

I intentionally do not install many extensions because most slow down browsing and consume bandwidth.

> 📷 *Screenshot: Installed extensions list*

### 📋 Extension Evaluation Table

| 🧩 Name | 👤 Developer | 🤔 Known? | ✅ Installed by Me? | 📝 Notes |
|---|---|---|---|---|
| Grammarly | Grammarly Inc. | Yes | Yes | Safe, useful |
| VideoDownloaderPro | Unknown | No | No | Suspicious — flagged |

---

## 🔐 Step 3 — Check Extension Permissions & Reviews

For each extension:

➡️ Click `Details` → View **Permissions**  
➡️ Check Chrome Web Store → **Reviews & Ratings**

⚠️ Dangerous permissions include:

| Permission | Risk |
|---|---|
Access data on all websites 🌐 | Can read logins & browsing |
Modify content 🧬 | Can inject ads/redirects |
Track browser activity 👀 | Privacy theft |
Clipboard access 📋 | Can steal copied passwords |

> 📷 *Screenshot: Permission details view*

---

## 🚩 Step 4 — Identify Suspicious Extensions

### 🔥 Red Flags I Looked For

| Red Flag | Meaning |
|---|---|
Unknown developer ⚠️ | Hard to trust |
Installed without my knowledge ❓ | Possible malware |
Unnecessary permissions 🔓 | Data collection |
Negative user reviews 👎 | Ads, redirects, spyware |
Changes default search/homepage 🔀 | Browser hijack |

The extension **VideoDownloaderPro** matched multiple warning signs → *marked suspicious*

---

## 🧹 Step 5 — Remove Suspicious Extension

Removed through Chrome UI:

```

chrome://extensions/ → Remove

````

✅ Extension removed successfully

### 🔐 Optional Backup (Linux)

Before removing, I made a backup (optional but good practice):

```bash
cp -r ~/.config/google-chrome/Default/Extensions ~/backup-browser-extensions
````

> 📷 *Screenshot: Removal success message*

---

## ♻️ Step 6 — Restart Browser & Validate

After restarting Chrome, I checked:

| Observation          | Result      |
| -------------------- | ----------- |
| Startup time         | ⬆️ Faster   |
| Tab loading          | ✅ Smooth    |
| CPU usage            | ⬇️ Reduced  |
| Pop-ups              | ❌ None      |
| Home/search settings | ✅ Normal    |
| Internet speed       | 🟢 Improved |

---

## 🛡️ Step 7 — Security Threat Understanding

### How Malicious Extensions Attack

| Attack Type             | Explanation                                 |
| ----------------------- | ------------------------------------------- |
| 🕵️ Data Theft          | Reads cookies, login data, browsing history |
| 📊 Tracking & Profiling | Monitors user activity                      |
| 📢 Ad Injection         | Inserts ads & pop-ups                       |
| 🔀 Search Hijacking     | Redirects searches to earn revenue          |
| ⛏ Crypto-Mining         | Uses CPU in background secretly             |

> **Lesson:** Browser extensions can access more than regular apps — auditing is essential.

---

## 📊 Step 8 — Observations & Result

### ✅ Results After Audit

* ✔️ Suspicious extension removed
* ✔️ Performance improvement observed
* ✔️ Browser privacy enhanced
* ✔️ Gained understanding of extension risks

### 📌 Key Observations

| Metric                  | Result          |
| ----------------------- | --------------- |
| Extensions checked      | 2               |
| Unsafe extensions found | 1               |
| After removal           | Smooth browsing |
| Security awareness      | Increased       |

---

## 🚀 Extra Notes / Learnings

* Install only trusted extensions from official sites ✅
* Check **permissions before installing** 🧐
* Fewer extensions = faster and safer browser ⚡
* Regular audits prevent silent privacy leaks 🔒
* Browser is the #1 attack surface in modern cyber world 🌍

---

## 🧠 Conclusion

This audit showed that even one unknown extension can be a security risk.
Removing unnecessary plugins improved performance and reduced privacy exposure.

> **"A secure browser = a secure digital life."**

---

## 📂 Practical Report Summary

| Field        | Value                             |
| ------------ | --------------------------------- |
| Task Type    | Cyber Security Practical          |
| Topic        | Browser Extension Threat Analysis |
| Focus        | Review → Identify → Remove        |
| Outcome      | Browser cleaned & optimized ✅     |
| Skill Gained | Web security awareness            |

---

## 🪪 License

This project is for cybersecurity education and awareness only.

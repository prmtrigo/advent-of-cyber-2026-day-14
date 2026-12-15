# Day 14 — Malware Fundamentals, Info Stealers & Browser Credential Theft

## 📌 Overview & Scenario
During "Blackout" week in Wareville, McSkidy discovered a stealthy background program left behind by **The GET Bandits** (Echo and Techo) that silently extracted credentials stored inside web browsers across town. The objective of this challenge is to understand malware fundamentals and common myths, differentiate major malware categories (with a focus on **info stealers**), observe a safe stand-in info stealer in a lab environment against browser-saved logins versus a password manager vault, and reinforce defensive habits.

## 🛠️ Tools & Concepts Used
* **Tools & Commands:** Terminal (`cd`, `ls`), `./peek-passwords.sh` (with `peek-passwords.py` helper and `--target vault` flag)
* **Concepts:** Malware vs. Myths, Malware Taxonomy (Virus, Worm, Trojan, Ransomware, Spyware/Info Stealer, Adware), Info Stealers, Local Encryption Key Exposure in Browsers, Password Managers, Multi-Factor Authentication (MFA), Safe Software Downloads

---

## 🔍 Investigation & Walkthrough

### Step 1: Malware Categories & Why Info Stealers Target Browsers
Reviewed common malware types—including viruses, worms, Trojans, ransomware, spyware/info stealers, and adware—and debunked common misconceptions (such as assuming malware is always obvious, only comes from shady sites, or is completely stopped by antivirus alone).

Analyzed why browser password storage is vulnerable to info stealers:
* Info stealers typically arrive disguised as cracked/free software, fake installers, deceptive ads/search links, or malicious email attachments.
* Although browsers scramble (encrypt) saved passwords on disk, the decryption key is stored on the same machine so the browser can autofill credentials automatically.
* Running under the user's context, an info stealer can request that key and decrypt saved credentials rapidly.

### Step 2: Running the Safe Info Stealer Stand-In
Navigated to the quarantined tool directory on the lab machine and ran the practice script against browser data:

```bash
cd ~/recovered-tool
ls
./peek-passwords.sh
```

The script extracted and printed simulated saved logins in plain text, exposing the challenge flag (`THM{y0ur_br0ws3r_sp1lls_secr3ts}`).

### Step 3: Testing Defense with a Password Manager Vault
Tested the same tool against Van Freezy's password manager vault target:

```bash
./peek-passwords.sh --target vault
```

Because the vault relies on a master password rather than leaving an automatically accessible decryption key exposed to a quick file grab on the machine, the script retrieved `Nothing` from the vault.

---

## ✅ Challenge Answers

| Question | Answer |
| :--- | :--- |
| What two words is "malware" short for? | `Malicious software` |
| Which type of malware pretends to be something safe so that you'll open it? | `Trojan` |
| Which type of malware quietly watches and steals your data? (One word) | `Spyware` |
| According to this task, what should you use instead of your browser to store your passwords? (Two words) | `Password Manager` |
| What is the name of the security habit, often called "two-step verification," that requires a second thing besides your password to log in? (Two words, or its three-letter abbreviation) | `Multi-Factor Authentication` |
| The info stealer can read your scrambled browser passwords because the key that unlocks them is kept on the same [ ? ] as the passwords. (One word) | `Computer` |
| Is a cracked copy of expensive software a safe way to save money? (Yea/Nay) | `Nay` |
| What is the flag hidden among the stolen logins? | `THM{y0ur_br0ws3r_sp1lls_secr3ts}` |
| When you pointed the tool at the password manager vault, what did it manage to steal? (One word) | `Nothing` |

---

## 🛡️ Mitigation & Defensive Takeaways
* **Use a Dedicated Password Manager:** Store credentials in a locked password manager vault using unique passwords per account, and clear saved passwords from web browsers to shrink the attack surface for info stealers.
* **Enable MFA & Combine Controls:** Turn on Multi-Factor Authentication across accounts while recognizing that no single control is foolproof on its own—defense works best when combining strong access controls with good endpoint habits.
* **Download Software Only from Trusted Sources:** Obtain applications from official vendor websites or trusted stores, and avoid cracked software, unverified installers, or suspicious ads/links.
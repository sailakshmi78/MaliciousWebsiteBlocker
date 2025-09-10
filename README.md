# 🛡️ Malicious Website Blocker

A GUI-based cybersecurity tool built with **Python** and **Tkinter** that detects and blocks malicious websites on your system. The tool simulates a terminal-style hacker interface with animation, email verification, and password protection.

---

## 🚀 Features

✅ Stylish matrix-style GUI interface  
✅ Detects malicious websites via:
- Keyword-based inspection
- Local blacklist checking  
✅ Password is auto-generated and sent to your email  
✅ Requires correct password input to proceed  
✅ Blocks websites by modifying the system `hosts` file  
✅ Redirects malicious domains to `127.0.0.1` (localhost)  
✅ Easily unblock websites from the GUI  
✅ 👁️/🙈 Toggle for password visibility  
✅ Built-in project info HTML viewer

---

## 🧠 How It Works

1. You enter a website URL.
2. The tool checks if it's malicious using:
   - Known keywords (`phishing`, `malware`, etc.)
   - A local blacklist of suspicious domains
3. If suspicious, it generates a unique password and emails it to you.
4. Once you enter the correct password, the tool:
   - Adds the domain to your system’s `hosts` file
   - Redirects it to `127.0.0.1`, effectively blocking access
5. You can unblock the website anytime from the GUI.

---

## 📂 Folder Structure
## 📂 Folder Structure

```
MaliciousWebsiteBlocker/
│
├── app.py                 # Main GUI code
├── README.md              # Project documentation
├── .gitignore             # Ignore __pycache__, .venv etc.
├── LICENSE                # (Optional) Project license file
├── templates/
│   └── personal_info.html
├── utils/
│   ├── blocker.py         # System-level block/unblock logic
│   ├── email_utils.py     # Email sending logic
│   ├── password_utils.py  # Password generation
│   ├── website_utils.py   # Malicious detection logic
│   ├── hacker_image.py    # Base64-encoded hacker image
│   └── __pycache__/       # Python cache (ignored)
├── README.md
├── .gitignore
└── requirements.txt
```

---

## ⚙️ Requirements

- Python 3.10+
- Internet connection (for sending emails)
- Administrator rights (to modify `hosts` file)

Install dependencies:
```bash
pip install pillow

# Activate virtual environment (if created)
.venv\Scripts\activate

# Run the app
python app.py


✉️ Email Setup
Make sure email_utils.py is configured to use your sender email (Gmail recommended) and an app-specific password.

🧪 Example Malicious Domains for Testing
phishing.com

malicious-site.org

scamlogin.net

virusload.cc

Try blocking any of them to see the system-level blocking in action.

👨‍💻 Author: Sai Lakshmi Karanam
🎓 AIML | Cybersecurity Enthusiast | Cloud Certified
📫 Email: sailakshmikaranam78@gmail.com

🛑 Disclaimer
This tool is intended for educational use only. Editing the system hosts file can affect DNS behavior. Use it responsibly and only on systems you control.

🌐 License
This project is open-source and free to use under the MIT License.

## 🖥️ Create EXE File (Optional)
To generate a standalone executable:

```bash
pip install pyinstaller
pyinstaller --onefile --windowed app.py

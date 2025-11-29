## 📩 Gmail CLI Utility

A Python command-line tool to **fetch, read, reply, and send Gmail messages** using the Gmail API with OAuth.
Built with modular classes for easy extension.

---

### 🔧 Features

| Feature                       | Status |
| ----------------------------- | ------ |
| Fetch last N emails           | ✔      |
| Fetch by sender email         | ✔      |
| Reply to a message (by index) | ✔      |
| Send email with attachments   | ✔      |
| OAuth-based authentication    | ✔      |

---

### 🛠 Requirements

* Python 3.8+
* Google API Credentials (`credentials.json`)
* Gmail API enabled in Google Cloud Console
* Installed dependencies:

```bash
pip install --upgrade google-api-python-client google-auth-httplib2 google-auth-oauthlib
```

---

### 🚀 Usage

Run the CLI:

```bash
python main.py
```

Menu interface provides options to:

```
1) Fetch last N mails
2) Fetch mails by email address
3) Reply to any of the recent mails
4) Send a new email (with attachments)
5) Exit
```

---

### 🔐 Security Notice

Add these to `.gitignore` (already recommended):

```
credentials.json
token.json
__pycache__/
```

Never upload Gmail credentials publicly.

---

### 📄 Project Structure

```
gmail-cli/
 ├── main.py
 ├── auth.py
 ├── reader.py
 ├── sender.py
 ├── utils.py
 ├── config.py
 ├── credentials.json   (ignored)
 ├── token.json         (ignored)
```

---

### ⭐ Contributions & Ideas

PRs and feature suggestions are welcome.
If you use it — consider giving the repo a ⭐.

---


Just say **"extend README"** 🚀
